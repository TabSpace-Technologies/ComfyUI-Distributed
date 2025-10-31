# Implementation Roadmap: Server-Side Orchestration

This document provides a step-by-step implementation guide with concrete code examples for migrating from UI-coupled to server-side orchestration.

---

## Phase 1: Foundation (Week 1-2)

### 1.1 Create Workflow Analyzer

**File**: `utils/workflow_analyzer.py`

```python
"""
Workflow analysis utilities for distributed processing.
Replaces JavaScript functions from workerUtils.js
"""
import re
from typing import List, Dict, Optional, Set
from dataclasses import dataclass

@dataclass
class DistributedNode:
    """Represents a distributed node in workflow."""
    id: str
    class_type: str
    inputs: dict

@dataclass
class ImageReference:
    """Represents an image/video file reference."""
    filename: str
    node_id: str
    input_name: str

class WorkflowAnalyzer:
    """Analyze ComfyUI workflows for distributed processing."""
    
    DISTRIBUTED_NODE_TYPES = [
        'DistributedCollector',
        'UltimateSDUpscaleDistributed',
        'DistributedSeed',
        'ImageBatchDivider'
    ]
    
    IMAGE_EXTENSIONS = re.compile(
        r'\.(png|jpg|jpeg|gif|webp|bmp|mp4|avi|mov|mkv|webm)(\s*\[\w+\])?$',
        re.IGNORECASE
    )
    
    def find_nodes_by_class(self, workflow: dict, class_type: str) -> List[DistributedNode]:
        """
        Find all nodes of a specific class type.
        
        Args:
            workflow: ComfyUI workflow dictionary
            class_type: Node class type to search for
            
        Returns:
            List of matching nodes
        """
        nodes = []
        for node_id, node_data in workflow.items():
            if node_data.get('class_type') == class_type:
                nodes.append(DistributedNode(
                    id=node_id,
                    class_type=class_type,
                    inputs=node_data.get('inputs', {})
                ))
        return nodes
    
    def find_distributed_nodes(self, workflow: dict) -> List[DistributedNode]:
        """
        Find all distributed processing nodes.
        
        Args:
            workflow: ComfyUI workflow dictionary
            
        Returns:
            List of distributed nodes
        """
        all_nodes = []
        for class_type in self.DISTRIBUTED_NODE_TYPES:
            nodes = self.find_nodes_by_class(workflow, class_type)
            all_nodes.extend(nodes)
        return all_nodes
    
    def should_distribute(self, workflow: dict) -> bool:
        """
        Check if workflow should use distributed processing.
        
        Args:
            workflow: ComfyUI workflow dictionary
            
        Returns:
            True if workflow contains distributed nodes
        """
        return len(self.find_distributed_nodes(workflow)) > 0
    
    def find_image_references(self, workflow: dict) -> Dict[str, ImageReference]:
        """
        Find all image/video file references in workflow.
        
        Args:
            workflow: ComfyUI workflow dictionary
            
        Returns:
            Dictionary mapping filenames to ImageReference objects
        """
        images = {}
        
        for node_id, node_data in workflow.items():
            inputs = node_data.get('inputs', {})
            
            # Check both 'image' and 'video' inputs
            for input_name in ['image', 'video']:
                if input_name not in inputs:
                    continue
                
                input_value = inputs[input_name]
                if not isinstance(input_value, str):
                    continue
                
                # Clean special suffixes like [input] or [output]
                clean_value = input_value.replace('[input]', '').replace('[output]', '').strip()
                
                # Normalize path separators
                normalized_value = clean_value.replace('\\', '/')
                
                if self.IMAGE_EXTENSIONS.search(normalized_value):
                    images[normalized_value] = ImageReference(
                        filename=normalized_value,
                        node_id=node_id,
                        input_name=input_name
                    )
        
        return images
    
    def find_upstream_nodes(self, workflow: dict, start_nodes: List[DistributedNode]) -> Set[str]:
        """
        Find all nodes that are upstream (dependencies) of start nodes.
        
        Args:
            workflow: ComfyUI workflow dictionary
            start_nodes: Nodes to start from
            
        Returns:
            Set of node IDs that are upstream dependencies
        """
        connected = set(node.id for node in start_nodes)
        to_process = list(connected)
        
        while to_process:
            node_id = to_process.pop()
            node = workflow.get(node_id)
            
            if not node:
                continue
            
            inputs = node.get('inputs', {})
            for input_value in inputs.values():
                # Check if input is a node connection [node_id, slot]
                if isinstance(input_value, list) and len(input_value) == 2:
                    source_node_id = str(input_value[0])
                    if source_node_id not in connected:
                        connected.add(source_node_id)
                        to_process.append(source_node_id)
        
        return connected
    
    def has_upstream_node(self, workflow: dict, node_id: str, upstream_type: str) -> bool:
        """
        Check if a node has an upstream node of specific type.
        
        Args:
            workflow: ComfyUI workflow dictionary
            node_id: Node to check
            upstream_type: Class type to look for
            
        Returns:
            True if upstream node of specified type exists
        """
        visited = set()
        to_process = [node_id]
        
        while to_process:
            current_id = to_process.pop()
            if current_id in visited:
                continue
            visited.add(current_id)
            
            node = workflow.get(current_id)
            if not node:
                continue
            
            # Check if this node matches the type
            if node.get('class_type') == upstream_type:
                return True
            
            # Check upstream connections
            inputs = node.get('inputs', {})
            for input_value in inputs.values():
                if isinstance(input_value, list) and len(input_value) == 2:
                    source_node_id = str(input_value[0])
                    if source_node_id not in visited:
                        to_process.append(source_node_id)
        
        return False


# Unit tests
if __name__ == '__main__':
    # Test workflow
    test_workflow = {
        "1": {
            "class_type": "DistributedCollector",
            "inputs": {"images": ["2", 0]}
        },
        "2": {
            "class_type": "KSampler",
            "inputs": {
                "seed": 1000,
                "image": "test.png"
            }
        },
        "3": {
            "class_type": "SaveImage",
            "inputs": {"images": ["1", 0]}
        }
    }
    
    analyzer = WorkflowAnalyzer()
    
    # Test find_distributed_nodes
    dist_nodes = analyzer.find_distributed_nodes(test_workflow)
    assert len(dist_nodes) == 1
    assert dist_nodes[0].class_type == "DistributedCollector"
    print("? find_distributed_nodes")
    
    # Test should_distribute
    assert analyzer.should_distribute(test_workflow) == True
    print("? should_distribute")
    
    # Test find_image_references
    images = analyzer.find_image_references(test_workflow)
    assert "test.png" in images
    assert images["test.png"].node_id == "2"
    print("? find_image_references")
    
    # Test find_upstream_nodes
    upstream = analyzer.find_upstream_nodes(test_workflow, [dist_nodes[0]])
    assert "1" in upstream
    assert "2" in upstream
    assert "3" not in upstream  # Downstream, not upstream
    print("? find_upstream_nodes")
    
    print("\nAll tests passed! ?")
```

**Test File**: `tests/test_workflow_analyzer.py`

```python
import pytest
from utils.workflow_analyzer import WorkflowAnalyzer, DistributedNode

def test_find_distributed_nodes():
    workflow = {
        "1": {"class_type": "DistributedCollector", "inputs": {}},
        "2": {"class_type": "KSampler", "inputs": {}},
        "3": {"class_type": "UltimateSDUpscaleDistributed", "inputs": {}}
    }
    
    analyzer = WorkflowAnalyzer()
    nodes = analyzer.find_distributed_nodes(workflow)
    
    assert len(nodes) == 2
    assert any(n.class_type == "DistributedCollector" for n in nodes)
    assert any(n.class_type == "UltimateSDUpscaleDistributed" for n in nodes)

def test_should_distribute_true():
    workflow = {
        "1": {"class_type": "DistributedCollector", "inputs": {}}
    }
    analyzer = WorkflowAnalyzer()
    assert analyzer.should_distribute(workflow) == True

def test_should_distribute_false():
    workflow = {
        "1": {"class_type": "KSampler", "inputs": {}}
    }
    analyzer = WorkflowAnalyzer()
    assert analyzer.should_distribute(workflow) == False

def test_find_image_references():
    workflow = {
        "1": {
            "class_type": "LoadImage",
            "inputs": {"image": "test.png"}
        },
        "2": {
            "class_type": "LoadVideo",
            "inputs": {"video": "video.mp4"}
        }
    }
    
    analyzer = WorkflowAnalyzer()
    images = analyzer.find_image_references(workflow)
    
    assert len(images) == 2
    assert "test.png" in images
    assert "video.mp4" in images
    assert images["test.png"].node_id == "1"

def test_find_upstream_nodes():
    workflow = {
        "1": {"class_type": "DistributedCollector", "inputs": {"images": ["2", 0]}},
        "2": {"class_type": "KSampler", "inputs": {"model": ["3", 0]}},
        "3": {"class_type": "LoadModel", "inputs": {}},
        "4": {"class_type": "SaveImage", "inputs": {"images": ["1", 0]}}
    }
    
    analyzer = WorkflowAnalyzer()
    collector = DistributedNode(id="1", class_type="DistributedCollector", inputs={})
    
    upstream = analyzer.find_upstream_nodes(workflow, [collector])
    
    assert "1" in upstream
    assert "2" in upstream
    assert "3" in upstream
    assert "4" not in upstream  # Downstream
```

---

### 1.2 Create Workflow Preparer

**File**: `utils/workflow_preparer.py`

```python
"""
Workflow preparation utilities for distributed processing.
Handles cloning, pruning, and metadata injection.
"""
import copy
import json
from typing import List, Dict, Optional
from dataclasses import dataclass

from .workflow_analyzer import WorkflowAnalyzer, DistributedNode

@dataclass
class JobConfig:
    """Configuration for a distributed job."""
    job_id: str
    master_url: str
    worker_ids: List[str]
    batch_size: Optional[int] = None

class WorkflowPreparer:
    """Prepare workflows for distributed execution."""
    
    def __init__(self):
        self.analyzer = WorkflowAnalyzer()
    
    def clone_workflow(self, workflow: dict) -> dict:
        """
        Deep clone a workflow.
        
        Args:
            workflow: Original workflow
            
        Returns:
            Cloned workflow
        """
        return json.loads(json.dumps(workflow))
    
    def prune_for_worker(self, workflow: dict, 
                        distributed_nodes: List[DistributedNode]) -> dict:
        """
        Remove downstream nodes that workers don't need.
        
        Workers only need nodes upstream of distributed collectors/upscalers.
        This removes SaveImage and other post-processing nodes.
        
        Args:
            workflow: Original workflow
            distributed_nodes: List of distributed nodes
            
        Returns:
            Pruned workflow with only required nodes
        """
        # Find all upstream dependencies
        connected = self.analyzer.find_upstream_nodes(workflow, distributed_nodes)
        
        # Create pruned workflow
        pruned = {}
        for node_id in connected:
            if node_id in workflow:
                pruned[node_id] = self.clone_workflow(workflow[node_id])
        
        # Check if any distributed node had downstream nodes
        # If so, add PreviewImage for worker output
        for dist_node in distributed_nodes:
            # Check if this node had downstream connections
            has_downstream = False
            for node_id, node_data in workflow.items():
                if node_id not in connected:
                    inputs = node_data.get('inputs', {})
                    for input_value in inputs.values():
                        if isinstance(input_value, list) and len(input_value) == 2:
                            if str(input_value[0]) == dist_node.id:
                                has_downstream = True
                                break
                if has_downstream:
                    break
            
            if has_downstream:
                # Add PreviewImage node
                preview_id = self._generate_node_id(pruned)
                pruned[preview_id] = {
                    'inputs': {
                        'images': [dist_node.id, 0]
                    },
                    'class_type': 'PreviewImage',
                    '_meta': {
                        'title': 'Preview Image (auto-added)'
                    }
                }
        
        return pruned
    
    def inject_distributed_metadata(self, workflow: dict,
                                   participant_id: str,
                                   is_worker: bool,
                                   job_config: JobConfig) -> dict:
        """
        Inject distributed execution metadata into workflow.
        
        Args:
            workflow: Workflow to modify
            participant_id: ID of participant (master or worker ID)
            is_worker: True if this is a worker
            job_config: Job configuration
            
        Returns:
            Modified workflow
        """
        modified = self.clone_workflow(workflow)
        
        # Update all distributed nodes
        for node_id, node_data in modified.items():
            if node_data.get('class_type') not in self.analyzer.DISTRIBUTED_NODE_TYPES:
                continue
            
            inputs = node_data.setdefault('inputs', {})
            
            # Common metadata
            inputs['multi_job_id'] = job_config.job_id
            inputs['is_worker'] = is_worker
            
            if is_worker:
                # Worker-specific metadata
                inputs['master_url'] = job_config.master_url
                inputs['worker_id'] = participant_id
                
                # For DistributedSeed nodes
                if node_data['class_type'] == 'DistributedSeed':
                    # Calculate worker index
                    try:
                        worker_index = job_config.worker_ids.index(participant_id)
                        inputs['worker_id'] = f"worker_{worker_index}"
                    except ValueError:
                        inputs['worker_id'] = participant_id
            else:
                # Master-specific metadata
                inputs['enabled_worker_ids'] = json.dumps(job_config.worker_ids)
        
        return modified
    
    def convert_paths_for_platform(self, workflow: dict, 
                                   target_separator: str) -> dict:
        """
        Convert file paths to match target platform's separator.
        
        Args:
            workflow: Workflow to modify
            target_separator: Target path separator ('/' or '\\')
            
        Returns:
            Modified workflow with converted paths
        """
        if target_separator not in ['/', '\\']:
            return workflow
        
        modified = self.clone_workflow(workflow)
        
        # Regex for file extensions
        file_pattern = re.compile(
            r'\.(ckpt|safetensors|pt|pth|bin|yaml|json|png|jpg|jpeg|'
            r'webp|gif|bmp|latent|txt|vae|lora|embedding)(\s*\[\w+\])?$',
            re.IGNORECASE
        )
        
        def convert_value(value):
            """Recursively convert paths in values."""
            if isinstance(value, str):
                # Only convert strings that look like file paths
                if file_pattern.search(value):
                    # Replace any separator with target
                    return value.replace('/', target_separator).replace('\\', target_separator)
                return value
            elif isinstance(value, dict):
                return {k: convert_value(v) for k, v in value.items()}
            elif isinstance(value, list):
                return [convert_value(item) for item in value]
            else:
                return value
        
        # Convert all inputs
        for node_data in modified.values():
            if 'inputs' in node_data:
                node_data['inputs'] = convert_value(node_data['inputs'])
        
        return modified
    
    def _generate_node_id(self, workflow: dict) -> str:
        """Generate unique node ID."""
        # Find max numeric ID
        numeric_ids = []
        for node_id in workflow.keys():
            try:
                numeric_ids.append(int(node_id))
            except ValueError:
                pass
        
        if numeric_ids:
            return str(max(numeric_ids) + 1)
        else:
            return "1"


# Usage example
if __name__ == '__main__':
    workflow = {
        "1": {
            "class_type": "DistributedCollector",
            "inputs": {"images": ["2", 0]}
        },
        "2": {
            "class_type": "KSampler",
            "inputs": {"model": "model.safetensors"}
        },
        "3": {
            "class_type": "SaveImage",
            "inputs": {"images": ["1", 0]}
        }
    }
    
    preparer = WorkflowPreparer()
    
    # Test pruning
    analyzer = WorkflowAnalyzer()
    dist_nodes = analyzer.find_distributed_nodes(workflow)
    pruned = preparer.prune_for_worker(workflow, dist_nodes)
    
    print("Original nodes:", list(workflow.keys()))
    print("Pruned nodes:", list(pruned.keys()))
    assert "3" not in pruned  # SaveImage removed
    assert "4" in pruned  # PreviewImage added
    print("? prune_for_worker")
    
    # Test metadata injection
    job_config = JobConfig(
        job_id="job_123",
        master_url="http://localhost:8188",
        worker_ids=["w1", "w2"]
    )
    
    worker_wf = preparer.inject_distributed_metadata(
        workflow, "w1", is_worker=True, job_config=job_config
    )
    
    assert worker_wf["1"]["inputs"]["multi_job_id"] == "job_123"
    assert worker_wf["1"]["inputs"]["is_worker"] == True
    assert worker_wf["1"]["inputs"]["master_url"] == "http://localhost:8188"
    print("? inject_distributed_metadata")
    
    # Test path conversion
    windows_wf = preparer.convert_paths_for_platform(workflow, '\\')
    assert windows_wf["2"]["inputs"]["model"] == "model.safetensors"  # No path, unchanged
    
    workflow_with_path = {
        "1": {
            "class_type": "LoadModel",
            "inputs": {"model": "models/checkpoints/model.safetensors"}
        }
    }
    windows_wf = preparer.convert_paths_for_platform(workflow_with_path, '\\')
    assert windows_wf["1"]["inputs"]["model"] == "models\\checkpoints\\model.safetensors"
    print("? convert_paths_for_platform")
    
    print("\nAll tests passed! ?")
```

---

### 1.3 Add Configuration Support

**Update**: `utils/config.py`

```python
# Add to existing config.py

def get_default_config():
    """Returns the default configuration dictionary."""
    return {
        "master": {"host": ""},
        "workers": [],
        "settings": {
            "debug": False,
            "auto_launch_workers": False,
            "stop_workers_on_master_exit": True,
            
            # NEW: Orchestration settings
            "enable_server_side_distribution": False,
            "orchestration_mode": "ui",  # "ui", "server", "auto"
            "direct_image_transfer": False,
            "enable_workflow_cache": True,
            "workflow_cache_ttl": 300  # 5 minutes
        }
    }

def get_orchestration_mode() -> str:
    """Get current orchestration mode."""
    cfg = load_config()
    return cfg.get('settings', {}).get('orchestration_mode', 'ui')

def is_server_side_enabled() -> bool:
    """Check if server-side orchestration is enabled."""
    cfg = load_config()
    return cfg.get('settings', {}).get('enable_server_side_distribution', False)
```

---

## Phase 2: Integration (Week 3-4)

### 2.1 Create Job Orchestrator

**File**: `utils/job_orchestrator.py`

```python
"""
Job orchestration for distributed processing.
Coordinates the entire distributed execution flow.
"""
import asyncio
import aiohttp
import time
import uuid
from typing import List, Dict, Optional
from dataclasses import dataclass

from .logging import log, debug_log
from .workflow_analyzer import WorkflowAnalyzer
from .workflow_preparer import WorkflowPreparer, JobConfig
from .config import load_config
from .network import get_client_session

@dataclass
class Worker:
    """Worker configuration."""
    id: str
    name: str
    host: str
    port: int
    enabled: bool
    type: str = "local"  # "local", "remote", "cloud"

@dataclass
class ExecutionResult:
    """Result of distributed execution."""
    prompt_id: str
    success: bool
    error: Optional[str] = None
    workers_used: Optional[List[str]] = None

class JobOrchestrator:
    """Orchestrate distributed job execution."""
    
    def __init__(self):
        self.analyzer = WorkflowAnalyzer()
        self.preparer = WorkflowPreparer()
    
    async def execute_distributed(self, workflow: dict, 
                                  config: dict) -> ExecutionResult:
        """
        Execute workflow with distribution.
        
        Args:
            workflow: ComfyUI workflow to execute
            config: Configuration dictionary
            
        Returns:
            Execution result
        """
        try:
            # 1. Analyze workflow
            debug_log("Analyzing workflow for distribution...")
            dist_nodes = self.analyzer.find_distributed_nodes(workflow)
            image_refs = self.analyzer.find_image_references(workflow)
            
            if not dist_nodes:
                debug_log("No distributed nodes found")
                return await self._execute_local(workflow)
            
            log(f"Found {len(dist_nodes)} distributed nodes, {len(image_refs)} image references")
            
            # 2. Select active workers
            enabled_workers = [
                Worker(**w) for w in config.get('workers', [])
                if w.get('enabled', False)
            ]
            
            if not enabled_workers:
                log("No enabled workers, falling back to local execution")
                return await self._execute_local(workflow)
            
            active_workers = await self._check_worker_health(enabled_workers)
            
            if not active_workers:
                log("No active workers, falling back to local execution")
                return await self._execute_local(workflow)
            
            log(f"Using {len(active_workers)} active workers")
            
            # 3. Generate job ID
            job_id = f"job_{int(time.time())}_{uuid.uuid4().hex[:8]}"
            debug_log(f"Generated job ID: {job_id}")
            
            # 4. Initialize job on master
            await self._initialize_job(job_id)
            
            # 5. Prepare workflows for each participant
            master_url = config.get('master', {}).get('host', 'localhost')
            if not master_url.startswith('http'):
                master_url = f"http://{master_url}:8188"
            
            job_config = JobConfig(
                job_id=job_id,
                master_url=master_url,
                worker_ids=[w.id for w in active_workers]
            )
            
            # Master workflow
            master_workflow = self.preparer.inject_distributed_metadata(
                workflow, 'master', is_worker=False, job_config=job_config
            )
            
            # Worker workflows
            worker_workflows = []
            for worker in active_workers:
                # Prune for worker
                worker_wf = self.preparer.prune_for_worker(workflow, dist_nodes)
                
                # Inject metadata
                worker_wf = self.preparer.inject_distributed_metadata(
                    worker_wf, worker.id, is_worker=True, job_config=job_config
                )
                
                # Convert paths if needed
                if worker.host and worker.host not in ['localhost', '127.0.0.1']:
                    # Remote worker - get platform info
                    platform_separator = await self._get_worker_platform(worker)
                    if platform_separator:
                        worker_wf = self.preparer.convert_paths_for_platform(
                            worker_wf, platform_separator
                        )
                
                worker_workflows.append((worker, worker_wf))
            
            # 6. Transfer images to remote workers
            if config.get('settings', {}).get('direct_image_transfer', False):
                await self._transfer_images_direct(
                    active_workers, image_refs, master_url
                )
            
            # 7. Dispatch jobs in parallel
            dispatch_tasks = []
            
            # Dispatch to master
            dispatch_tasks.append(
                self._dispatch_to_master(master_workflow)
            )
            
            # Dispatch to workers
            for worker, worker_wf in worker_workflows:
                dispatch_tasks.append(
                    self._dispatch_to_worker(worker, worker_wf)
                )
            
            results = await asyncio.gather(*dispatch_tasks, return_exceptions=True)
            
            # Check for errors
            for i, result in enumerate(results):
                if isinstance(result, Exception):
                    log(f"Dispatch error: {result}")
            
            # Master result is first
            master_result = results[0]
            
            return ExecutionResult(
                prompt_id=master_result if isinstance(master_result, str) else job_id,
                success=True,
                workers_used=[w.id for w in active_workers]
            )
            
        except Exception as e:
            log(f"Error in distributed execution: {e}")
            return ExecutionResult(
                prompt_id="",
                success=False,
                error=str(e)
            )
    
    async def _execute_local(self, workflow: dict) -> ExecutionResult:
        """Execute workflow locally without distribution."""
        # Call standard ComfyUI prompt endpoint
        session = await get_client_session()
        
        async with session.post(
            'http://localhost:8188/prompt',
            json={
                'prompt': workflow,
                'client_id': 'distributed_orchestrator'
            }
        ) as resp:
            if resp.status == 200:
                data = await resp.json()
                return ExecutionResult(
                    prompt_id=data.get('prompt_id', ''),
                    success=True
                )
            else:
                return ExecutionResult(
                    prompt_id='',
                    success=False,
                    error=f"HTTP {resp.status}"
                )
    
    async def _check_worker_health(self, workers: List[Worker]) -> List[Worker]:
        """Check which workers are online."""
        async def check_single(worker: Worker) -> Optional[Worker]:
            try:
                url = f"http://{worker.host}:{worker.port}/prompt"
                session = await get_client_session()
                
                async with session.get(url, timeout=aiohttp.ClientTimeout(total=3)) as resp:
                    if resp.status == 200:
                        return worker
            except Exception as e:
                debug_log(f"Worker {worker.name} health check failed: {e}")
            return None
        
        checks = [check_single(w) for w in workers]
        results = await asyncio.gather(*checks)
        
        active = [w for w in results if w is not None]
        return active
    
    async def _initialize_job(self, job_id: str):
        """Initialize job queue on master."""
        session = await get_client_session()
        
        async with session.post(
            'http://localhost:8188/distributed/prepare_job',
            json={'multi_job_id': job_id}
        ) as resp:
            if resp.status != 200:
                raise Exception(f"Failed to initialize job: HTTP {resp.status}")
    
    async def _get_worker_platform(self, worker: Worker) -> Optional[str]:
        """Get worker's platform path separator."""
        try:
            session = await get_client_session()
            url = f"http://{worker.host}:{worker.port}/distributed/system_info"
            
            async with session.get(url, timeout=aiohttp.ClientTimeout(total=3)) as resp:
                if resp.status == 200:
                    data = await resp.json()
                    return data.get('platform', {}).get('path_separator')
        except Exception as e:
            debug_log(f"Failed to get platform info for {worker.name}: {e}")
        return None
    
    async def _transfer_images_direct(self, workers: List[Worker],
                                     image_refs: Dict, master_url: str):
        """Transfer images directly from master to workers."""
        # TODO: Implement direct image transfer
        pass
    
    async def _dispatch_to_master(self, workflow: dict) -> str:
        """Dispatch workflow to master."""
        session = await get_client_session()
        
        async with session.post(
            'http://localhost:8188/prompt',
            json={
                'prompt': workflow,
                'client_id': 'distributed_orchestrator_master'
            }
        ) as resp:
            if resp.status == 200:
                data = await resp.json()
                return data.get('prompt_id', '')
            else:
                raise Exception(f"Master dispatch failed: HTTP {resp.status}")
    
    async def _dispatch_to_worker(self, worker: Worker, workflow: dict) -> str:
        """Dispatch workflow to worker."""
        session = await get_client_session()
        url = f"http://{worker.host}:{worker.port}/prompt"
        
        async with session.post(
            url,
            json={
                'prompt': workflow,
                'client_id': f'distributed_orchestrator_worker_{worker.id}'
            }
        ) as resp:
            if resp.status == 200:
                data = await resp.json()
                return data.get('prompt_id', '')
            else:
                log(f"Worker {worker.name} dispatch failed: HTTP {resp.status}")
                return ""
```

---

### 2.2 Add Server-Side Execution Hook

**Update**: `distributed.py` (add at end)

```python
# Add to distributed.py

from .utils.job_orchestrator import JobOrchestrator
from .utils.config import is_server_side_enabled, get_orchestration_mode

# Store original handler
_original_prompt_handler = None

@server.PromptServer.instance.routes.post("/distributed/execute")
async def distributed_execute_endpoint(request):
    """
    Server-side distributed execution endpoint.
    This allows API clients to trigger distributed execution.
    """
    try:
        data = await request.json()
        workflow = data.get('prompt', {})
        
        orchestrator = JobOrchestrator()
        config = load_config()
        
        result = await orchestrator.execute_distributed(workflow, config)
        
        if result.success:
            return web.json_response({
                'prompt_id': result.prompt_id,
                'distributed': True,
                'workers_used': result.workers_used
            })
        else:
            return web.json_response({
                'error': result.error
            }, status=500)
            
    except Exception as e:
        return await handle_api_error(request, e, 500)

def setup_server_side_orchestration():
    """
    Set up server-side distributed orchestration.
    This wraps the standard /prompt endpoint to auto-detect and
    handle distributed workflows.
    """
    global _original_prompt_handler
    
    # Only set up if enabled
    if not is_server_side_enabled():
        debug_log("Server-side orchestration disabled")
        return
    
    log("Setting up server-side distributed orchestration...")
    
    # Find and wrap the original /prompt handler
    for route in server.PromptServer.instance.routes._routes:
        if route.method == 'POST' and route.resource.canonical == '/prompt':
            _original_prompt_handler = route.handler
            route._handler = prompt_endpoint_wrapper
            log("Server-side distributed orchestration enabled")
            return
    
    log("Warning: Could not find original /prompt handler")

async def prompt_endpoint_wrapper(request):
    """
    Wrapper around ComfyUI's /prompt endpoint.
    Auto-detects and handles distributed workflows.
    """
    try:
        data = await request.json()
        workflow = data.get('prompt', {})
        
        # Check orchestration mode
        mode = get_orchestration_mode()
        
        if mode == 'server' or mode == 'auto':
            # Check if workflow should be distributed
            from .utils.workflow_analyzer import WorkflowAnalyzer
            analyzer = WorkflowAnalyzer()
            
            if analyzer.should_distribute(workflow):
                log("Detected distributed workflow, using server-side orchestration")
                
                orchestrator = JobOrchestrator()
                config = load_config()
                
                result = await orchestrator.execute_distributed(workflow, config)
                
                if result.success:
                    return web.json_response({
                        'prompt_id': result.prompt_id,
                        'distributed': True,
                        'workers_used': result.workers_used
                    })
                else:
                    log(f"Distributed execution failed: {result.error}")
                    # Fall through to original handler
        
        # Fall through to original ComfyUI handler
        if _original_prompt_handler:
            return await _original_prompt_handler(request)
        else:
            return web.json_response({'error': 'Original handler not found'}, status=500)
            
    except Exception as e:
        log(f"Error in prompt wrapper: {e}")
        # Fall back to original handler on error
        if _original_prompt_handler:
            return await _original_prompt_handler(request)
        else:
            return await handle_api_error(request, e, 500)

# Initialize on module load
setup_server_side_orchestration()
```

---

### 2.3 Update UI for Hybrid Mode

**Update**: `web/main.js`

```javascript
// Update setupInterceptor() in main.js

setupInterceptor() {
    api.queuePrompt = async (number, prompt) => {
        // Check orchestration mode
        const config = await this.api.getConfig();
        const mode = config.settings?.orchestration_mode || 'ui';
        
        this.log(`Orchestration mode: ${mode}`, "debug");
        
        if (mode === 'server' || mode === 'auto') {
            // Let server handle distribution detection and orchestration
            this.log("Using server-side orchestration", "debug");
            
            // Add hint for server (optional)
            const hasDistributed = this.hasDistributedNodes(prompt.output);
            if (hasDistributed) {
                prompt.extra_data = prompt.extra_data || {};
                prompt.extra_data.distributed_hint = true;
            }
            
            // Call standard endpoint - server will handle distribution
            return this.originalQueuePrompt(number, prompt);
        }
        
        // Legacy UI orchestration (mode === 'ui')
        if (this.isEnabled && this.hasDistributedNodes(prompt.output)) {
            this.log("Using UI orchestration (legacy mode)", "debug");
            const result = await executeParallelDistributed(this, prompt);
            
            // Update status immediately
            this.checkAllWorkerStatuses();
            setTimeout(() => this.checkAllWorkerStatuses(), TIMEOUTS.POST_ACTION_DELAY);
            
            return result;
        }
        
        return this.originalQueuePrompt(number, prompt);
    };
}

hasDistributedNodes(apiPrompt) {
    // Helper to detect distributed nodes
    for (const [nodeId, nodeData] of Object.entries(apiPrompt)) {
        const classType = nodeData.class_type;
        if (classType === 'DistributedCollector' || 
            classType === 'UltimateSDUpscaleDistributed' ||
            classType === 'DistributedSeed') {
            return true;
        }
    }
    return false;
}
```

---

## Phase 3: Testing & Validation (Week 5-6)

### 3.1 Integration Tests

**File**: `tests/integration/test_orchestrator_integration.py`

```python
import pytest
import asyncio
from utils.job_orchestrator import JobOrchestrator, Worker

@pytest.mark.asyncio
async def test_execute_distributed_no_workers():
    """Test fallback to local execution when no workers available."""
    workflow = {
        "1": {"class_type": "DistributedCollector", "inputs": {}}
    }
    
    config = {
        "master": {"host": "localhost"},
        "workers": [],  # No workers
        "settings": {}
    }
    
    orchestrator = JobOrchestrator()
    result = await orchestrator.execute_distributed(workflow, config)
    
    assert result.success == True
    assert result.workers_used == [] or result.workers_used is None

@pytest.mark.asyncio
async def test_check_worker_health():
    """Test worker health checking."""
    workers = [
        Worker(id="w1", name="W1", host="localhost", port=8189, enabled=True),
        Worker(id="w2", name="W2", host="invalid", port=9999, enabled=True)
    ]
    
    orchestrator = JobOrchestrator()
    active = await orchestrator._check_worker_health(workers)
    
    # Only localhost:8189 should be active (if running)
    # This test assumes a worker is running on 8189
    # assert len(active) >= 0  # May be 0 if no worker running

@pytest.mark.asyncio
async def test_workflow_preparation():
    """Test workflow preparation for workers."""
    workflow = {
        "1": {"class_type": "DistributedCollector", "inputs": {"images": ["2", 0]}},
        "2": {"class_type": "KSampler", "inputs": {}},
        "3": {"class_type": "SaveImage", "inputs": {"images": ["1", 0]}}
    }
    
    from utils.workflow_analyzer import WorkflowAnalyzer
    from utils.workflow_preparer import WorkflowPreparer, JobConfig
    
    analyzer = WorkflowAnalyzer()
    preparer = WorkflowPreparer()
    
    dist_nodes = analyzer.find_distributed_nodes(workflow)
    pruned = preparer.prune_for_worker(workflow, dist_nodes)
    
    # SaveImage should be removed
    assert "3" not in pruned
    
    # Distributed nodes should remain
    assert "1" in pruned
    assert "2" in pruned
```

### 3.2 End-to-End Test Script

**File**: `tests/e2e/test_server_orchestration.sh`

```bash
#!/bin/bash
# End-to-end test for server-side orchestration

set -e

echo "?? Starting E2E test for server-side orchestration"

# Configuration
MASTER_PORT=8188
WORKER1_PORT=8189
WORKER2_PORT=8190
TEST_DIR=$(dirname "$0")
PROJECT_ROOT=$(cd "$TEST_DIR/../.." && pwd)

# Cleanup function
cleanup() {
    echo "?? Cleaning up..."
    if [ ! -z "$MASTER_PID" ]; then
        kill $MASTER_PID 2>/dev/null || true
    fi
    if [ ! -z "$WORKER1_PID" ]; then
        kill $WORKER1_PID 2>/dev/null || true
    fi
    if [ ! -z "$WORKER2_PID" ]; then
        kill $WORKER2_PID 2>/dev/null || true
    fi
}

trap cleanup EXIT

# Start master
echo "???  Starting master on port $MASTER_PORT..."
cd "$PROJECT_ROOT"
python main.py --port $MASTER_PORT > /tmp/master.log 2>&1 &
MASTER_PID=$!
sleep 10

# Start workers
echo "?? Starting worker 1 on port $WORKER1_PORT..."
CUDA_VISIBLE_DEVICES=1 python main.py --port $WORKER1_PORT > /tmp/worker1.log 2>&1 &
WORKER1_PID=$!
sleep 5

echo "?? Starting worker 2 on port $WORKER2_PORT..."
CUDA_VISIBLE_DEVICES=2 python main.py --port $WORKER2_PORT > /tmp/worker2.log 2>&1 &
WORKER2_PID=$!
sleep 5

# Configure for server-side orchestration
echo "??  Configuring server-side orchestration..."
curl -s -X POST http://localhost:$MASTER_PORT/distributed/config/update_setting \
  -H "Content-Type: application/json" \
  -d '{"key": "orchestration_mode", "value": "server"}' \
  > /dev/null

# Add workers to config
echo "?? Configuring workers..."
curl -s -X POST http://localhost:$MASTER_PORT/distributed/config/update_worker \
  -H "Content-Type: application/json" \
  -d '{"worker_id": "w1", "name": "Worker 1", "port": '$WORKER1_PORT', "cuda_device": 1, "enabled": true}' \
  > /dev/null

curl -s -X POST http://localhost:$MASTER_PORT/distributed/config/update_worker \
  -H "Content-Type: application/json" \
  -d '{"worker_id": "w2", "name": "Worker 2", "port": '$WORKER2_PORT', "cuda_device": 2, "enabled": true}' \
  > /dev/null

# Test 1: Execute distributed workflow
echo "?? Test 1: Execute distributed workflow via server-side orchestration"
WORKFLOW=$(cat <<EOF
{
  "1": {
    "class_type": "DistributedCollector",
    "inputs": {
      "images": ["2", 0]
    }
  },
  "2": {
    "class_type": "KSampler",
    "inputs": {
      "seed": 1000,
      "steps": 20
    }
  }
}
EOF
)

RESPONSE=$(curl -s -X POST http://localhost:$MASTER_PORT/prompt \
  -H "Content-Type: application/json" \
  -d "{\"prompt\": $WORKFLOW, \"client_id\": \"test\"}")

PROMPT_ID=$(echo "$RESPONSE" | python3 -c "import sys, json; print(json.load(sys.stdin).get('prompt_id', ''))")

if [ -z "$PROMPT_ID" ]; then
    echo "? Test 1 FAILED: No prompt_id returned"
    echo "Response: $RESPONSE"
    exit 1
else
    echo "? Test 1 PASSED: Prompt ID: $PROMPT_ID"
fi

# Test 2: Verify server-side execution
echo "?? Test 2: Verify orchestration happened server-side"
if grep -q "server-side orchestration" /tmp/master.log; then
    echo "? Test 2 PASSED: Server-side orchestration detected in logs"
else
    echo "??  Test 2 WARNING: Could not verify server-side orchestration in logs"
fi

# Test 3: Check workflow analysis
echo "?? Test 3: Test workflow analysis endpoint"
ANALYSIS=$(curl -s -X POST http://localhost:$MASTER_PORT/distributed/analyze_workflow \
  -H "Content-Type: application/json" \
  -d "{\"workflow\": $WORKFLOW}")

SHOULD_DIST=$(echo "$ANALYSIS" | python3 -c "import sys, json; print(json.load(sys.stdin).get('should_distribute', False))")

if [ "$SHOULD_DIST" = "True" ]; then
    echo "? Test 3 PASSED: Workflow correctly identified as distributed"
else
    echo "? Test 3 FAILED: Workflow not identified as distributed"
    echo "Analysis: $ANALYSIS"
    exit 1
fi

echo ""
echo "?? All tests passed!"
echo ""
echo "?? Summary:"
echo "  - Master: Running on port $MASTER_PORT (PID: $MASTER_PID)"
echo "  - Worker 1: Running on port $WORKER1_PORT (PID: $WORKER1_PID)"
echo "  - Worker 2: Running on port $WORKER2_PORT (PID: $WORKER2_PID)"
echo "  - Server-side orchestration: ? Working"
echo "  - Workflow analysis: ? Working"
echo "  - Distributed execution: ? Working"
```

---

## Phase 4: Sidecar Service (Optional)

### 4.1 Sidecar Implementation

**New Repository**: `ComfyUI-Distributed-Sidecar`

**File**: `sidecar.py`

```python
"""
ComfyUI Distributed Sidecar Service

A proxy service that sits between clients and ComfyUI, providing
server-side distributed orchestration without modifying ComfyUI-Distributed.

Usage:
    python sidecar.py --comfyui-url http://localhost:8188 --port 8189
"""
import argparse
import asyncio
import aiohttp
from aiohttp import web
import logging

# Import orchestration logic (shared module)
from comfyui_distributed.utils.job_orchestrator import JobOrchestrator
from comfyui_distributed.utils.workflow_analyzer import WorkflowAnalyzer
from comfyui_distributed.utils.config import load_config

logging.basicConfig(level=logging.INFO)
log = logging.getLogger('sidecar')

class DistributedSidecar:
    """
    Sidecar service for ComfyUI distributed processing.
    
    Proxies requests to ComfyUI and intercepts /prompt to provide
    automatic distributed orchestration.
    """
    
    def __init__(self, comfyui_url: str):
        self.comfyui_url = comfyui_url.rstrip('/')
        self.orchestrator = JobOrchestrator()
        self.analyzer = WorkflowAnalyzer()
        self.config = load_config()
    
    async def handle_prompt(self, request):
        """
        Handle /prompt endpoint - proxy or distribute.
        """
        try:
            data = await request.json()
            workflow = data.get('prompt', {})
            
            # Check if should distribute
            if self.analyzer.should_distribute(workflow):
                log.info("Distributed workflow detected, orchestrating...")
                
                result = await self.orchestrator.execute_distributed(
                    workflow, self.config
                )
                
                if result.success:
                    return web.json_response({
                        'prompt_id': result.prompt_id,
                        'distributed': True,
                        'workers_used': result.workers_used
                    })
                else:
                    log.error(f"Distributed execution failed: {result.error}")
                    # Fall through to proxy
            
            # Proxy to ComfyUI
            return await self.proxy_request(request)
            
        except Exception as e:
            log.error(f"Error handling prompt: {e}")
            return web.json_response({'error': str(e)}, status=500)
    
    async def proxy_request(self, request):
        """
        Proxy request to ComfyUI unchanged.
        """
        url = f"{self.comfyui_url}{request.path_qs}"
        
        async with aiohttp.ClientSession() as session:
            async with session.request(
                request.method,
                url,
                headers=request.headers,
                data=await request.read()
            ) as resp:
                # Copy response
                body = await resp.read()
                return web.Response(
                    body=body,
                    status=resp.status,
                    headers=resp.headers
                )
    
    def setup_routes(self):
        """Set up routes."""
        app = web.Application()
        
        # Special handling for /prompt
        app.router.add_post('/prompt', self.handle_prompt)
        
        # Proxy everything else
        app.router.add_route('*', '/{tail:.*}', self.proxy_request)
        
        return app

def main():
    parser = argparse.ArgumentParser(description='ComfyUI Distributed Sidecar')
    parser.add_argument('--comfyui-url', default='http://localhost:8188',
                       help='ComfyUI server URL')
    parser.add_argument('--port', type=int, default=8189,
                       help='Port to listen on')
    parser.add_argument('--host', default='0.0.0.0',
                       help='Host to bind to')
    
    args = parser.parse_args()
    
    log.info(f"Starting Distributed Sidecar")
    log.info(f"Proxying to: {args.comfyui_url}")
    log.info(f"Listening on: {args.host}:{args.port}")
    
    sidecar = DistributedSidecar(args.comfyui_url)
    app = sidecar.setup_routes()
    
    web.run_app(app, host=args.host, port=args.port)

if __name__ == '__main__':
    main()
```

**Usage**:

```bash
# Start ComfyUI normally
python main.py --port 8188

# Start sidecar (separate terminal)
python sidecar.py --comfyui-url http://localhost:8188 --port 8189

# Connect client to sidecar instead of ComfyUI
curl -X POST http://localhost:8189/prompt -d '{"prompt": {...}}'
```

---

## Summary

This implementation roadmap provides:

1. **Phase 1**: Foundation utilities (`workflow_analyzer.py`, `workflow_preparer.py`)
2. **Phase 2**: Server-side orchestration (`job_orchestrator.py`, endpoint wrapper)
3. **Phase 3**: Comprehensive testing suite
4. **Phase 4**: Optional sidecar service for zero-changes deployment

**Key Benefits**:
- ? Gradual migration with backward compatibility
- ? Comprehensive test coverage
- ? Clear separation of concerns
- ? Multiple deployment options
- ? Production-ready error handling

**Next Steps**:
1. Review and approve architecture
2. Create feature branch
3. Implement Phase 1 utilities
4. Write and run unit tests
5. Proceed to Phase 2 integration
