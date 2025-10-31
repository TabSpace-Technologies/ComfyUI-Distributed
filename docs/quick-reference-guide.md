# Quick Reference Guide: Distributed Processing Decoupling

## TL;DR

**Problem**: Distributed processing orchestration is tightly coupled with the UI (browser JavaScript).

**Solution**: Move orchestration logic to server-side using a **sidecar pattern** for minimal code changes.

**Goal**: Enable distributed execution without requiring a browser (API, CLI, scripts).

---

## Key Issues

| Issue | Impact | Location |
|-------|--------|----------|
| **UI orchestrates execution** | Cannot distribute without browser | `web/main.js`, `web/executionUtils.js` |
| **Workflow manipulation in JS** | Hard to maintain, test, reuse | `web/workerUtils.js` |
| **Image transfer via browser** | Inefficient, memory overhead | `web/executionUtils.js` |
| **Execution interception** | Fragile monkey-patching | `web/main.js:setupInterceptor()` |

---

## Current Architecture

```
Browser UI ? Orchestrates Everything ? Master + Workers
  ?
  ?? Workflow analysis
  ?? Worker health checks  
  ?? Workflow cloning
  ?? Job dispatch
  ?? Image transfers

PROBLEM: Server is passive, waits for UI commands
```

## Target Architecture

```
Browser UI ? Queue Prompt ? Server Orchestrator ? Master + Workers
                               ?
                               ?? Auto-detect distributed workflows
                               ?? Prepare and dispatch jobs
                               ?? Coordinate execution

BENEFIT: Server is active, UI is optional
```

---

## File Organization

### Current Coupling

```
web/
??? main.js                    # ? Orchestration logic
??? executionUtils.js          # ? Job preparation
??? workerUtils.js             # ? Workflow manipulation
??? apiClient.js               # ? API wrapper (OK)
??? ui.js                      # ? UI rendering (OK)

distributed.py                 # ??  Passive API endpoints
distributed_upscale.py         # ? Processing logic (OK)

utils/
??? usdu_management.py         # ? Job management (OK)
??? config.py                  # ? Configuration (OK)
??? async_helpers.py           # ? Async utilities (OK)
```

### Proposed Structure

```
web/
??? main.js                    # ? UI only
??? ui.js                      # ? Rendering
??? apiClient.js               # ? API calls

distributed.py                 # ? Active orchestration
distributed_orchestrator.py    # ?? NEW: Orchestration logic
distributed_upscale.py         # ? Processing (unchanged)

utils/
??? workflow_analyzer.py       # ?? NEW: Detect distributed nodes
??? workflow_preparer.py       # ?? NEW: Clone/prune workflows
??? job_orchestrator.py        # ?? NEW: Coordinate execution
??? image_transfer.py          # ?? NEW: Direct transfers
??? usdu_management.py         # ? Existing (unchanged)
??? config.py                  # ? Existing (unchanged)
```

---

## Migration Strategy

### Phase 1: Extract to Python (No Breaking Changes)

**Goal**: Create server-side utilities that replicate UI logic.

**Tasks**:
1. Create `utils/workflow_analyzer.py`
   ```python
   class WorkflowAnalyzer:
       def find_distributed_nodes(self, workflow: dict) -> List[Node]
       def should_distribute(self, workflow: dict) -> bool
       def find_image_references(self, workflow: dict) -> Dict[str, ImageRef]
   ```

2. Create `utils/workflow_preparer.py`
   ```python
   class WorkflowPreparer:
       def prune_for_worker(self, workflow: dict, nodes: List) -> dict
       def inject_distributed_metadata(self, workflow: dict, config: JobConfig) -> dict
       def convert_paths_for_platform(self, workflow: dict, platform: str) -> dict
   ```

3. Create `utils/job_orchestrator.py`
   ```python
   class JobOrchestrator:
       async def execute_distributed(self, workflow: dict, config: Config) -> Result
       async def _check_worker_health(self, workers: List) -> List
       async def _transfer_images(self, jobs: List, images: Dict) -> None
   ```

**Timeline**: 1-2 weeks  
**Risk**: Low (no existing code changes)

### Phase 2: Add Server-Side Hook (Opt-In)

**Goal**: Enable server-side orchestration with configuration flag.

**Tasks**:
1. Add configuration flag:
   ```json
   {
     "settings": {
       "enable_server_side_distribution": false,
       "orchestration_mode": "ui"  // "ui", "server", or "auto"
     }
   }
   ```

2. Wrap `/prompt` endpoint:
   ```python
   @server.PromptServer.instance.routes.post("/prompt")
   async def prompt_endpoint_wrapper(request):
       data = await request.json()
       config = load_config()
       
       if config.get('settings', {}).get('enable_server_side_distribution'):
           analyzer = WorkflowAnalyzer()
           if analyzer.should_distribute(data['prompt']):
               orchestrator = JobOrchestrator()
               return await orchestrator.execute_distributed(data['prompt'], config)
       
       return await original_prompt_handler(request)
   ```

3. Update UI to respect mode:
   ```javascript
   setupInterceptor() {
       api.queuePrompt = async (number, prompt) => {
           const mode = this.config.settings.orchestration_mode || 'ui';
           
           if (mode === 'server') {
               // Let server handle distribution
               return this.originalQueuePrompt(number, prompt);
           }
           
           // Legacy UI orchestration
           if (this.hasDistributedNodes(prompt.output)) {
               return executeParallelDistributed(this, prompt);
           }
           
           return this.originalQueuePrompt(number, prompt);
       };
   }
   ```

**Timeline**: 2-3 weeks  
**Risk**: Medium (requires careful integration)

### Phase 3: Sidecar Service (Optional, Zero Changes)

**Goal**: Separate service for orchestration.

**Tasks**:
1. Create new repository: `ComfyUI-Distributed-Sidecar`
2. Implement proxy + orchestration service
3. Listen on `:8189`, proxy to ComfyUI `:8188`
4. Intercept distributed workflows, handle them
5. Pass through everything else

**Benefits**:
- ? Zero changes to this repository
- ? Easy to enable/disable
- ? Independent versioning
- ? Can be deployed separately

**Timeline**: 3-4 weeks  
**Risk**: Low (completely separate)

---

## Code Examples

### Before: UI Orchestration

```javascript
// web/executionUtils.js (CURRENT)
export async function executeParallelDistributed(extension, promptWrapper) {
    const enabledWorkers = extension.enabledWorkers;
    const activeWorkers = await performPreflightCheck(extension, enabledWorkers);
    
    const collectorNodes = findNodesByClass(promptWrapper.output, "DistributedCollector");
    const job_id_map = new Map(...);
    
    for (const participantId of participants) {
        const jobApiPrompt = await prepareApiPromptForParticipant(
            extension, promptWrapper.output, participantId, options
        );
        
        if (participantId !== 'master') {
            jobApiPrompt = pruneWorkflowForWorker(extension, jobApiPrompt, allDistributedNodes);
        }
        
        jobs.push({type: 'worker', worker, prompt: jobApiPrompt});
    }
    
    await executeJobs(extension, jobs);
}
```

### After: Server-Side Orchestration

```python
# utils/job_orchestrator.py (NEW)
class JobOrchestrator:
    async def execute_distributed(self, workflow: dict, config: Config) -> Result:
        # 1. Analyze
        analyzer = WorkflowAnalyzer()
        dist_nodes = analyzer.find_distributed_nodes(workflow)
        image_refs = analyzer.find_image_references(workflow)
        
        # 2. Health check
        active_workers = await self._check_worker_health(config.enabled_workers)
        if not active_workers:
            return await self._execute_local(workflow)
        
        # 3. Generate job ID
        job_id = f"job_{int(time.time())}_{uuid.uuid4().hex[:8]}"
        
        # 4. Prepare workflows
        preparer = WorkflowPreparer()
        jobs = []
        
        # Master
        master_wf = preparer.inject_distributed_metadata(
            workflow, 'master', is_worker=False, 
            JobConfig(job_id=job_id, workers=active_workers)
        )
        jobs.append(MasterJob(workflow=master_wf))
        
        # Workers
        for worker in active_workers:
            worker_wf = preparer.prune_for_worker(workflow, dist_nodes)
            worker_wf = preparer.inject_distributed_metadata(
                worker_wf, worker.id, is_worker=True,
                JobConfig(job_id=job_id, master_url=config.master_url)
            )
            jobs.append(WorkerJob(worker=worker, workflow=worker_wf))
        
        # 5. Transfer images (direct)
        await self._transfer_images(jobs, image_refs)
        
        # 6. Dispatch
        results = await asyncio.gather(*[self._dispatch_job(job) for job in jobs])
        return results[0]  # Master result
```

---

## Testing Strategy

### Unit Tests

```python
# tests/test_workflow_analyzer.py
def test_find_distributed_nodes():
    workflow = {
        "1": {"class_type": "DistributedCollector", "inputs": {...}},
        "2": {"class_type": "KSampler", "inputs": {...}}
    }
    
    analyzer = WorkflowAnalyzer()
    nodes = analyzer.find_distributed_nodes(workflow)
    
    assert len(nodes) == 1
    assert nodes[0].class_type == "DistributedCollector"

def test_should_distribute():
    analyzer = WorkflowAnalyzer()
    
    # Has distributed nodes
    assert analyzer.should_distribute(workflow_with_collector) == True
    
    # No distributed nodes
    assert analyzer.should_distribute(workflow_standard) == False
```

### Integration Tests

```python
# tests/test_orchestrator.py
async def test_execute_distributed():
    config = Config(
        master_url="http://localhost:8188",
        enabled_workers=[
            Worker(id="w1", host="localhost", port=8189),
            Worker(id="w2", host="localhost", port=8190)
        ]
    )
    
    orchestrator = JobOrchestrator()
    result = await orchestrator.execute_distributed(workflow, config)
    
    assert result.success == True
    assert result.images.shape[0] == 5  # Batch of 5
```

### End-to-End Tests

```bash
# tests/e2e/test_distributed_execution.sh

# Start master
python main.py --port 8188 &
MASTER_PID=$!

# Start workers
python main.py --port 8189 &
WORKER1_PID=$!
python main.py --port 8190 &
WORKER2_PID=$!

# Wait for startup
sleep 5

# Execute distributed workflow
curl -X POST http://localhost:8188/prompt \
  -H "Content-Type: application/json" \
  -d @workflows/distributed-test.json

# Check result
# ...

# Cleanup
kill $MASTER_PID $WORKER1_PID $WORKER2_PID
```

---

## Configuration Reference

### Current Config (`gpu_config.json`)

```json
{
  "master": {
    "host": "192.168.1.100",
    "cuda_device": 0
  },
  "workers": [
    {
      "id": "worker_1",
      "name": "Worker 1",
      "host": "localhost",
      "port": 8189,
      "cuda_device": 1,
      "enabled": true,
      "type": "local"
    },
    {
      "id": "worker_2",
      "name": "Cloud Worker",
      "host": "worker.example.com",
      "port": 443,
      "enabled": true,
      "type": "cloud"
    }
  ],
  "settings": {
    "debug": false,
    "auto_launch_workers": false,
    "stop_workers_on_master_exit": true,
    "worker_timeout_seconds": 90
  }
}
```

### New Config (With Orchestration Mode)

```json
{
  "master": {
    "host": "192.168.1.100",
    "cuda_device": 0
  },
  "workers": [...],
  "settings": {
    "debug": false,
    "auto_launch_workers": false,
    "stop_workers_on_master_exit": true,
    "worker_timeout_seconds": 90,
    
    // NEW SETTINGS
    "enable_server_side_distribution": false,
    "orchestration_mode": "ui",  // "ui", "server", "auto"
    "direct_image_transfer": false,
    "enable_workflow_cache": true
  }
}
```

### Orchestration Modes

| Mode | Behavior | Use Case |
|------|----------|----------|
| `ui` | UI handles orchestration (current behavior) | Legacy, backward compatibility |
| `server` | Server auto-detects and orchestrates | API clients, CLI, scripts |
| `auto` | Server orchestrates if no UI, otherwise UI | Hybrid (gradual migration) |

---

## API Changes

### Existing Endpoints (Unchanged)

```
GET  /distributed/config
POST /distributed/config/update_worker
POST /distributed/launch_worker
POST /distributed/stop_worker
POST /distributed/prepare_job
POST /distributed/job_complete
POST /distributed/load_image
```

### New Endpoints

```
POST /distributed/analyze_workflow
  Request:  {"workflow": {...}}
  Response: {
    "should_distribute": true,
    "distributed_nodes": [...],
    "image_references": {...}
  }

POST /distributed/execute
  Request:  {"workflow": {...}, "options": {...}}
  Response: {
    "prompt_id": "abc123",
    "distributed": true,
    "workers_used": ["w1", "w2"]
  }

GET  /distributed/status/{prompt_id}
  Response: {
    "status": "processing",
    "completed": 3,
    "total": 5,
    "workers": {
      "w1": "processing",
      "w2": "complete"
    }
  }
```

---

## Performance Considerations

### Current (UI-Mediated)

```
Workflow Execution Time Breakdown:
?? Pre-flight checks:     2-3s  (UI ? Workers)
?? Workflow preparation:  0.5s  (Browser JS)
?? Image transfer:        5-10s (Master ? Browser ? Workers)
?? Job dispatch:          1-2s  (UI ? Master, UI ? Workers)
?? Processing:            30s   (Parallel)
?? Result collection:     2-3s  (Workers ? Master ? Browser)
Total: ~40-50s
```

### Proposed (Server-Side)

```
Workflow Execution Time Breakdown:
?? Pre-flight checks:     2-3s  (Server ? Workers, parallel)
?? Workflow preparation:  0.1s  (Python, native)
?? Image transfer:        2-3s  (Master ? Workers, direct)
?? Job dispatch:          0.5s  (Server ? Master, Server ? Workers)
?? Processing:            30s   (Parallel, unchanged)
?? Result collection:     2-3s  (Workers ? Master, direct)
Total: ~37-42s

Improvement: ~10-20% faster
```

### Optimizations

1. **Direct Image Transfer**
   - Before: Master ? Browser ? Worker (3 hops)
   - After: Master ? Worker (1 hop)
   - Savings: ~50% on transfer time

2. **Workflow Analysis Caching**
   ```python
   class WorkflowCache:
       def __init__(self):
           self._cache = {}
           self._ttl = 300  # 5 minutes
       
       def get(self, workflow_hash: str) -> Optional[Analysis]:
           # Return cached analysis if not expired
           pass
   ```

3. **Parallel Health Checks**
   ```python
   async def check_worker_health(workers: List[Worker]) -> List[Worker]:
       checks = [check_single_worker(w) for w in workers]
       results = await asyncio.gather(*checks, return_exceptions=True)
       return [w for w, r in zip(workers, results) if r and r.healthy]
   ```

---

## Debugging Guide

### Enable Debug Logging

```json
{
  "settings": {
    "debug": true
  }
}
```

```python
# In code
from .utils.logging import debug_log, log

debug_log("This only appears in debug mode")
log("This always appears")
```

### Check Orchestration Mode

```bash
# Check current config
curl http://localhost:8188/distributed/config | jq '.settings.orchestration_mode'

# Update mode
curl -X POST http://localhost:8188/distributed/config/update_setting \
  -H "Content-Type: application/json" \
  -d '{"key": "orchestration_mode", "value": "server"}'
```

### Trace Workflow Execution

```python
# Add tracing to orchestrator
class JobOrchestrator:
    async def execute_distributed(self, workflow: dict, config: Config):
        log(f"[TRACE] Starting distributed execution")
        log(f"[TRACE] Workers: {[w.name for w in config.enabled_workers]}")
        
        # Analysis
        log(f"[TRACE] Analyzing workflow...")
        nodes = analyzer.find_distributed_nodes(workflow)
        log(f"[TRACE] Found {len(nodes)} distributed nodes")
        
        # Dispatch
        log(f"[TRACE] Dispatching to {len(active_workers)} workers")
        # ...
```

### Common Issues

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Workers offline** | Pre-flight check fails | Check worker processes, firewall |
| **Timeout** | Processing hangs | Increase `worker_timeout_seconds` |
| **Image not found** | Worker errors on missing file | Check image transfer logs |
| **Path mismatch** | Worker can't load model | Check path conversion logic |
| **Memory error** | OOM during processing | Reduce batch size or tile size |

---

## Rollback Plan

If server-side orchestration causes issues:

1. **Disable via config**:
   ```json
   {"settings": {"orchestration_mode": "ui"}}
   ```

2. **Revert to UI orchestration**:
   - Set flag in UI
   - No code changes needed
   - Immediate fallback

3. **Emergency rollback**:
   ```bash
   git checkout main
   python main.py --port 8188
   ```

---

## Success Metrics

### Decoupling Checklist

- [ ] Server can execute distributed workflows without UI
- [ ] Configuration flag toggles orchestration mode
- [ ] Python utilities replicate all UI logic
- [ ] API clients can trigger distributed execution
- [ ] Direct master-to-worker image transfers work
- [ ] Performance equals or exceeds current implementation
- [ ] All existing workflows continue to work
- [ ] Documentation updated

### Performance Targets

- [ ] Execution time: ? current or better
- [ ] Image transfer: ?50% faster
- [ ] Pre-flight checks: <3s for 5 workers
- [ ] Job dispatch: <1s overhead
- [ ] Memory usage: ? current

### Code Quality

- [ ] Unit test coverage: >80%
- [ ] Integration tests: All scenarios covered
- [ ] E2E tests: Pass on Linux, Windows, macOS
- [ ] No linter errors
- [ ] Type hints on all new code
- [ ] Docstrings on all public functions

---

## Next Steps

### Immediate (This Week)

1. Review architecture document
2. Set up development branch: `feature/server-side-orchestration`
3. Create `utils/workflow_analyzer.py` with basic tests
4. Port `findNodesByClass()` from JS to Python

### Short-Term (Next 2 Weeks)

1. Complete all Phase 1 utilities
2. Write comprehensive unit tests
3. Create configuration flag structure
4. Begin Phase 2 integration

### Long-Term (Next 1-2 Months)

1. Complete server-side orchestration
2. Add sidecar service option
3. Deprecate UI orchestration (keep for compatibility)
4. Update all documentation

---

## Contact & Resources

- **Repository**: ComfyUI-Distributed
- **Documentation**: `/docs/distributed-architecture.md`
- **Visual Diagrams**: `/docs/visual-flow-diagrams.md`
- **This Guide**: `/docs/quick-reference-guide.md`

**Need Help?**
- Check existing issues
- Review architecture docs
- Read code comments
- Write tests first (TDD approach)

---

## Summary

**Current State**: ?? Tightly coupled with UI  
**Target State**: ?? Server-side first, UI optional  
**Migration Path**: ?? 3-phase approach, low risk  
**Timeline**: ?? 1-2 months for full migration  
**Benefits**: ?? API/CLI support, better performance, maintainable code

The key insight: Use the **Sidecar Pattern** for gradual, low-risk migration while maintaining full backward compatibility.
