# Appendix C: Python Simulation Framework

## C.1 Framework Overview

### C.1.1 Purpose and Scope

The Python Simulation Framework (PSF) presented in this appendix provides a comprehensive computational environment for modeling, simulating, and analyzing multi-agent systems within the context of agentic AI architectures. This framework serves as the primary implementation vehicle for the theoretical constructs developed throughout this monograph, enabling researchers and practitioners to validate architectural patterns, measure system performance, and visualize agent behaviors under various operational conditions.

The framework addresses three fundamental requirements identified in contemporary agentic AI research: (1) the need for reproducible simulation environments that capture the emergent properties of multi-agent interactions [1]; (2) the capability to measure and analyze the cost-complexity trade-offs inherent in large-scale agent deployments [2]; and (3) the provision of visualization tools that facilitate interpretation of complex system dynamics [3]. These requirements stem from the recognition that theoretical architectural proposals must be empirically validated through controlled simulation studies before deployment in production environments.

The scope of the framework encompasses agent representation, environmental modeling, interaction protocols, cost tracking, complexity measurement, and visualization generation. It is designed to be modular, extensible, and compatible with existing machine learning and agent-based modeling libraries. The framework supports both discrete-event and continuous-time simulation paradigms, accommodating the diverse temporal characteristics of agentic systems ranging from real-time responsive agents to batch-processing analytical agents.

### C.1.2 Architecture

The PSF adopts a layered architecture that separates concerns while maintaining tight integration between components. The architecture comprises four primary layers: the Foundation Layer, the Simulation Layer, the Measurement Layer, and the Presentation Layer.

The **Foundation Layer** provides core data structures, utility functions, and base classes upon which all other components depend. This layer includes agent state representations, message passing primitives, event scheduling mechanisms, and configuration management systems. The design follows the dependency inversion principle, ensuring that higher-level components depend on abstractions rather than concrete implementations [4].

The **Simulation Layer** implements the agent simulation environment, including agent lifecycle management, environmental state tracking, and interaction orchestration. This layer realizes the simulation engine that advances system state through discrete time steps or continuous integration, depending on the configured simulation mode. The layer supports both synchronous and asynchronous agent execution models, reflecting the diversity of coordination patterns in multi-agent systems [5].

The **Measurement Layer** provides instrumentation for capturing runtime metrics, computing complexity indicators, and aggregating cost data. This layer implements the measurement protocols necessary for empirical analysis of system behavior, including statistical sampling, time-series recording, and cross-sectional analysis capabilities.

The **Presentation Layer** encompasses visualization utilities and export functionality, transforming raw simulation data into interpretable graphical representations and structured output formats. This layer supports both real-time visualization during simulation execution and post-hoc analysis of recorded data.

### C.1.3 Dependencies

The framework is implemented in Python 3.9+ and depends on several well-established scientific computing libraries. Core dependencies include:

- **NumPy** (>=1.21.0): Provides efficient array operations and numerical computing primitives essential for agent state manipulation and statistical computations [6].
- **Pandas** (>=1.3.0): Enables structured data representation and time-series analysis for simulation outputs and measurement data [7].
- **Matplotlib** (>=3.4.0) and **Seaborn** (>=0.11.0): Support static visualization generation for agent behaviors, cost trajectories, and performance metrics [8].
- **NetworkX** (>=2.6.0): Facilitates graph-based representations of agent interaction networks and communication topologies [9].
- **SimPy** (>=4.0.0): Provides discrete-event simulation capabilities for modeling agent interactions with complex temporal dynamics [10].

Optional dependencies extend framework capabilities for specialized use cases:

- **Plotly** (>=5.0.0): Enables interactive web-based visualizations and dashboards.
- **TensorBoard** (>=2.8.0): Supports integration with machine learning experiment tracking workflows.
- **Ray** (>=1.10.0): Provides distributed execution capabilities for large-scale simulations.

The framework is designed to operate with minimal dependency footprint for basic simulations while leveraging additional libraries when available for enhanced functionality.



## C.2 Agent Simulation Environment

### C.2.1 Agent Representation

The framework represents agents through a hierarchical class structure that captures both generic agent properties and specialized behaviors. The base `Agent` class defines the fundamental interface that all agent implementations must satisfy, while specialized subclasses extend this interface for particular agent archetypes.

The agent representation incorporates three essential components: **state**, **behavior**, and **communication interface**. Agent state encompasses both internal variables (beliefs, goals, resources) and external perceptions (environmental observations, messages from other agents). The behavior component defines how agents transform state and generate actions in response to environmental stimuli. The communication interface specifies the protocols through which agents exchange information and coordinate activities.

The following code defines the base agent class and illustrates the core representation:

```python
"""
Agent Simulation Framework - Core Agent Representation
"""

from abc import ABC, abstractmethod
from typing import Dict, List, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import uuid
import numpy as np
from datetime import datetime


class AgentStatus(Enum):
    """Enumeration of possible agent states."""
    INITIALIZING = "initializing"
    ACTIVE = "active"
    SUSPENDED = "suspended"
    TERMINATED = "terminated"
    FAILED = "failed"


@dataclass
class AgentState:
    """
    Container for agent state variables.
    
    Attributes:
        beliefs: Dictionary of agent's beliefs about the environment
        goals: List of current agent objectives
        resources: Resource allocations and availability
        memory: Working memory for recent observations
        timestamp: Last state update time
    """
    beliefs: Dict[str, Any] = field(default_factory=dict)
    goals: List[str] = field(default_factory=list)
    resources: Dict[str, float] = field(default_factory=dict)
    memory: List[Dict[str, Any]] = field(default_factory=list)
    timestamp: datetime = field(default_factory=datetime.now)
    
    def update_belief(self, key: str, value: Any) -> None:
        """Update a specific belief with new information."""
        self.beliefs[key] = value
        self.timestamp = datetime.now()
    
    def add_observation(self, observation: Dict[str, Any], 
                        max_memory: int = 100) -> None:
        """Add observation to working memory with capacity limit."""
        self.memory.append(observation)
        if len(self.memory) > max_memory:
            self.memory.pop(0)


@dataclass
class Message:
    """
    Inter-agent communication message structure.
    
    Attributes:
        sender_id: Unique identifier of sending agent
        recipient_id: Target agent identifier (None for broadcast)
        message_type: Classification of message intent
        payload: Message content
        timestamp: Message creation time
        priority: Message priority level (higher = more urgent)
    """
    sender_id: str
    recipient_id: Optional[str]
    message_type: str
    payload: Dict[str, Any]
    timestamp: datetime = field(default_factory=datetime.now)
    priority: int = 0


class Agent(ABC):
    """
    Abstract base class for all agent implementations.
    
    This class defines the interface that all agents must implement,
    including perception, decision-making, action execution, and
    communication capabilities.
    
    Attributes:
        agent_id: Unique identifier for the agent
        agent_type: Classification of agent archetype
        state: Current agent state
        status: Current operational status
        message_queue: Pending incoming messages
    """
    
    def __init__(self, agent_type: str, 
                 initial_state: Optional[AgentState] = None,
                 config: Optional[Dict[str, Any]] = None):
        """
        Initialize agent with type, state, and configuration.
        
        Args:
            agent_type: Classification string for agent category
            initial_state: Starting agent state (default empty)
            config: Agent-specific configuration parameters
        """
        self.agent_id: str = str(uuid.uuid4())
        self.agent_type: str = agent_type
        self.state: AgentState = initial_state or AgentState()
        self.status: AgentStatus = AgentStatus.INITIALIZING
        self.message_queue: List[Message] = []
        self.config: Dict[str, Any] = config or {}
        self._action_history: List[Dict[str, Any]] = []
        
    @abstractmethod
    def perceive(self, environment_state: Dict[str, Any]) -> None:
        """
        Process environmental observations and update internal state.
        
        Args:
            environment_state: Current state of the simulation environment
        """
        pass
    
    @abstractmethod
    def decide(self) -> Dict[str, Any]:
        """
        Generate action plan based on current state and goals.
        
        Returns:
            Action specification dictionary
        """
        pass
    
    @abstractmethod
    def act(self, action: Dict[str, Any]) -> Dict[str, Any]:
        """
        Execute specified action and return outcome.
        
        Args:
            action: Action specification from decide()
            
        Returns:
            Action outcome with results and effects
        """
        pass
    
    def receive_message(self, message: Message) -> None:
        """
        Queue incoming message for processing.
        
        Args:
            message: Incoming message from another agent
        """
        self.message_queue.append(message)
        # Sort by priority (higher first)
        self.message_queue.sort(key=lambda m: -m.priority)
    
    def process_messages(self) -> List[Dict[str, Any]]:
        """
        Process all queued messages and generate responses.
        
        Returns:
            List of response actions triggered by messages
        """
        responses = []
        while self.message_queue:
            message = self.message_queue.pop(0)
            response = self._handle_message(message)
            if response:
                responses.append(response)
        return responses
    
    @abstractmethod
    def _handle_message(self, message: Message) -> Optional[Dict[str, Any]]:
        """
        Process individual message and optionally generate response.
        
        Args:
            message: Message to process
            
        Returns:
            Optional response action
        """
        pass
    
    def get_action_history(self) -> List[Dict[str, Any]]:
        """Return recorded action history."""
        return self._action_history.copy()
    
    def _record_action(self, action: Dict[str, Any], 
                       outcome: Dict[str, Any]) -> None:
        """Record executed action and its outcome."""
        self._action_history.append({
            'action': action,
            'outcome': outcome,
            'timestamp': datetime.now()
        })


class ReactiveAgent(Agent):
    """
    Simple reactive agent that maps perceptions directly to actions.
    
    Reactive agents maintain no internal state beyond immediate
    perceptions and use condition-action rules for decision-making.
    """
    
    def __init__(self, rules: List[Callable], **kwargs):
        """
        Initialize reactive agent with behavior rules.
        
        Args:
            rules: List of condition-action functions
        """
        super().__init__(agent_type="reactive", **kwargs)
        self.rules = rules
        self.current_perception: Dict[str, Any] = {}
        
    def perceive(self, environment_state: Dict[str, Any]) -> None:
        """Store current perception for rule matching."""
        self.current_perception = environment_state
        self.state.add_observation(environment_state)
        
    def decide(self) -> Dict[str, Any]:
        """Apply first matching rule to current perception."""
        for rule in self.rules:
            action = rule(self.current_perception)
            if action is not None:
                return action
        return {'type': 'noop', 'params': {}}
    
    def act(self, action: Dict[str, Any]) -> Dict[str, Any]:
        """Execute action and record outcome."""
        outcome = {
            'success': True,
            'effects': [f"Executed {action['type']}"],
            'timestamp': datetime.now()
        }
        self._record_action(action, outcome)
        return outcome
    
    def _handle_message(self, message: Message) -> Optional[Dict[str, Any]]:
        """Process message by treating it as perception."""
        self.current_perception['last_message'] = message
        return None


class DeliberativeAgent(Agent):
    """
    Deliberative agent with planning and goal-directed behavior.
    
    Deliberative agents maintain explicit goal representations and
    use planning algorithms to generate action sequences.
    """
    
    def __init__(self, planner: Optional[Callable] = None, **kwargs):
        """
        Initialize deliberative agent with planning capability.
        
        Args:
            planner: Function that generates plans from goals and state
        """
        super().__init__(agent_type="deliberative", **kwargs)
        self.planner = planner or self._default_planner
        self.current_plan: List[Dict[str, Any]] = []
        self.plan_index: int = 0
        
    def perceive(self, environment_state: Dict[str, Any]) -> None:
        """Update beliefs based on environmental observations."""
        for key, value in environment_state.items():
            self.state.update_belief(key, value)
        self.state.add_observation(environment_state)
        
    def decide(self) -> Dict[str, Any]:
        """Generate or continue executing plan."""
        if not self.current_plan or self.plan_index >= len(self.current_plan):
            # Generate new plan
            self.current_plan = self.planner(
                self.state.goals, 
                self.state.beliefs,
                self.config
            )
            self.plan_index = 0
        
        if self.current_plan and self.plan_index < len(self.current_plan):
            action = self.current_plan[self.plan_index]
            self.plan_index += 1
            return action
        
        return {'type': 'noop', 'params': {}}
    
    def act(self, action: Dict[str, Any]) -> Dict[str, Any]:
        """Execute planned action with effect simulation."""
        outcome = {
            'success': np.random.random() > 0.1,  # 90% success rate
            'effects': self._simulate_effects(action),
            'timestamp': datetime.now()
        }
        self._record_action(action, outcome)
        return outcome
    
    def _default_planner(self, goals: List[str], beliefs: Dict[str, Any],
                         config: Dict[str, Any]) -> List[Dict[str, Any]]:
        """Default planning algorithm (simple goal decomposition)."""
        plan = []
        for goal in goals:
            plan.append({
                'type': 'work_toward',
                'params': {'goal': goal, 'effort': config.get('effort', 1.0)}
            })
        return plan
    
    def _simulate_effects(self, action: Dict[str, Any]) -> List[str]:
        """Simulate action effects based on action type."""
        action_type = action.get('type', 'unknown')
        return [f"Effect of {action_type}"]
    
    def _handle_message(self, message: Message) -> Optional[Dict[str, Any]]:
        """Process message and potentially update goals."""
        if message.message_type == 'request':
            # Add request to goals
            self.state.goals.append(f"fulfill_request:{message.sender_id}")
            # Replan
            self.current_plan = []
        return None
```

### C.2.2 Environment Modeling

The environment model defines the context within which agents operate, including spatial structures, resource distributions, and dynamic conditions that evolve over time. The framework provides flexible environment representations that can be configured for diverse simulation scenarios.

```python
"""
Environment Modeling Components
"""

from typing import Set, Tuple
import numpy as np


class Environment:
    """
    Simulation environment managing state and agent interactions.
    
    The environment maintains the shared state that agents perceive
    and modify through their actions. It coordinates agent execution
    and enforces environmental dynamics.
    
    Attributes:
        env_id: Unique environment identifier
        dimensions: Spatial dimensions (if applicable)
        state: Current environmental state variables
        agents: Registered agent instances
        time_step: Current simulation time
        history: Record of state evolution
    """
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        """
        Initialize environment with configuration.
        
        Args:
            config: Environment configuration including dimensions,
                   initial state, and dynamics parameters
        """
        self.env_id = str(uuid.uuid4())
        self.config = config or {}
        self.dimensions = self.config.get('dimensions', (100, 100))
        self.state: Dict[str, Any] = self.config.get('initial_state', {})
        self.agents: Dict[str, Agent] = {}
        self.time_step: int = 0
        self.history: List[Dict[str, Any]] = []
        self._dynamics_fn = self.config.get('dynamics', self._default_dynamics)
        
    def register_agent(self, agent: Agent) -> str:
        """
        Register an agent in the environment.
        
        Args:
            agent: Agent instance to register
            
        Returns:
            Agent identifier
        """
        self.agents[agent.agent_id] = agent
        agent.status = AgentStatus.ACTIVE
        return agent.agent_id
    
    def unregister_agent(self, agent_id: str) -> bool:
        """
        Remove an agent from the environment.
        
        Args:
            agent_id: Identifier of agent to remove
            
        Returns:
            True if agent was removed, False otherwise
        """
        if agent_id in self.agents:
            self.agents[agent_id].status = AgentStatus.TERMINATED
            del self.agents[agent_id]
            return True
        return False
    
    def get_agent_positions(self) -> Dict[str, Tuple[float, ...]]:
        """
        Get spatial positions of all agents.
        
        Returns:
            Dictionary mapping agent IDs to position tuples
        """
        positions = {}
        for agent_id, agent in self.agents.items():
            pos = agent.state.beliefs.get('position', 
                                          (np.random.random() * self.dimensions[0],
                                           np.random.random() * self.dimensions[1]))
            positions[agent_id] = pos
        return positions
    
    def get_local_state(self, position: Tuple[float, ...], 
                        radius: float) -> Dict[str, Any]:
        """
        Get environmental state visible from a position.
        
        Args:
            position: Observation center point
            radius: Observation radius
            
        Returns:
            Local environmental state
        """
        # Get nearby agents
        nearby_agents = []
        for agent_id, pos in self.get_agent_positions().items():
            dist = np.sqrt(sum((p - q) ** 2 for p, q in zip(pos, position)))
            if dist <= radius:
                nearby_agents.append(agent_id)
        
        return {
            'position': position,
            'radius': radius,
            'nearby_agents': nearby_agents,
            'global_state': self.state,
            'time_step': self.time_step
        }
    
    def step(self) -> Dict[str, Any]:
        """
        Advance simulation by one time step.
        
        Returns:
            Step summary with state changes
        """
        # Record current state
        self.history.append({
            'time_step': self.time_step,
            'state': self.state.copy(),
            'agent_count': len(self.agents)
        })
        
        # Execute agent cycles
        agent_actions = {}
        for agent_id, agent in self.agents.items():
            if agent.status == AgentStatus.ACTIVE:
                # Perceive
                position = agent.state.beliefs.get('position', (0, 0))
                local_state = self.get_local_state(position, radius=50.0)
                agent.perceive(local_state)
                
                # Decide and act
                action = agent.decide()
                outcome = agent.act(action)
                agent_actions[agent_id] = {
                    'action': action,
                    'outcome': outcome
                }
        
        # Apply environmental dynamics
        self.state = self._dynamics_fn(self.state, agent_actions)
        
        # Process messages
        messages = self._route_messages()
        
        self.time_step += 1
        
        return {
            'time_step': self.time_step,
            'agent_actions': agent_actions,
            'messages_exchanged': len(messages),
            'state': self.state
        }
    
    def _route_messages(self) -> List[Message]:
        """
        Route messages between agents.
        
        Returns:
            List of successfully routed messages
        """
        routed = []
        for agent_id, agent in self.agents.items():
            responses = agent.process_messages()
            for response in responses:
                if 'recipient' in response:
                    recipient_id = response['recipient']
                    if recipient_id in self.agents:
                        message = Message(
                            sender_id=agent_id,
                            recipient_id=recipient_id,
                            message_type=response.get('type', 'response'),
                            payload=response.get('payload', {})
                        )
                        self.agents[recipient_id].receive_message(message)
                        routed.append(message)
        return routed
    
    def _default_dynamics(self, state: Dict[str, Any], 
                          actions: Dict[str, Dict[str, Any]]) -> Dict[str, Any]:
        """
        Default environmental dynamics (no change).
        
        Args:
            state: Current environmental state
            actions: Agent actions from this step
            
        Returns:
            Updated environmental state
        """
        new_state = state.copy()
        # Simple resource regeneration
        if 'resources' in new_state:
            new_state['resources'] = {
                k: min(v + 0.1, 100.0) 
                for k, v in new_state['resources'].items()
            }
        return new_state
    
    def run(self, num_steps: int, 
            callback: Optional[Callable] = None) -> List[Dict[str, Any]]:
        """
        Run simulation for specified number of steps.
        
        Args:
            num_steps: Number of simulation steps to execute
            callback: Optional callback function(step_result) called each step
            
        Returns:
            List of step results
        """
        results = []
        for _ in range(num_steps):
            result = self.step()
            results.append(result)
            if callback:
                callback(result)
        return results
```

### C.2.3 Interaction Simulation

Agent interactions are simulated through message passing and shared environment modifications. The framework supports various interaction patterns including direct messaging, broadcast communication, and indirect coordination through environmental state.

```python
"""
Interaction Simulation Components
"""

class InteractionSimulator:
    """
    Manages and simulates agent interactions.
    
    This class provides mechanisms for modeling different types
    of agent interactions with configurable reliability and latency.
    """
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        """
        Initialize interaction simulator.
        
        Args:
            config: Configuration for interaction parameters
        """
        self.config = config or {}
        self.message_success_rate = self.config.get('message_success_rate', 0.95)
        self.max_latency = self.config.get('max_latency', 1)
        self.interaction_log: List[Dict[str, Any]] = []
        
    def simulate_message(self, message: Message) -> bool:
        """
        Simulate message transmission with potential failure.
        
        Args:
            message: Message to transmit
            
        Returns:
            True if message delivered successfully
        """
        success = np.random.random() < self.message_success_rate
        self.interaction_log.append({
            'message': message,
            'delivered': success,
            'timestamp': datetime.now()
        })
        return success
    
    def simulate_negotiation(self, agents: List[Agent], 
                            issue: str,
                            max_rounds: int = 10) -> Dict[str, Any]:
        """
        Simulate multi-round negotiation between agents.
        
        Args:
            agents: Participating agents
            issue: Negotiation subject
            max_rounds: Maximum negotiation rounds
            
        Returns:
            Negotiation outcome
        """
        rounds = 0
        agreements = []
        
        while rounds < max_rounds and len(agreements) < len(agents):
            rounds += 1
            # Each agent proposes
            proposals = []
            for agent in agents:
                proposal = self._generate_proposal(agent, issue, rounds)
                proposals.append({
                    'agent_id': agent.agent_id,
                    'proposal': proposal
                })
            
            # Check for agreement
            if self._check_consensus(proposals):
                agreements = proposals
                break
        
        return {
            'issue': issue,
            'rounds': rounds,
            'agreements': agreements,
            'success': len(agreements) > 0
        }
    
    def _generate_proposal(self, agent: Agent, issue: str, 
                          round_num: int) -> Dict[str, Any]:
        """Generate agent proposal for negotiation."""
        return {
            'issue': issue,
            'offer': f"proposal_from_{agent.agent_id[:8]}",
            'round': round_num
        }
    
    def _check_consensus(self, proposals: List[Dict[str, Any]]) -> bool:
        """Check if proposals indicate consensus."""
        if len(proposals) < 2:
            return False
        # Simple consensus: all proposals match
        first_offer = proposals[0]['proposal']['offer']
        return all(p['proposal']['offer'] == first_offer for p in proposals)
```

### C.2.4 Configuration

The framework uses a hierarchical configuration system that allows specification of simulation parameters at multiple levels: default, scenario, and runtime.

```python
"""
Configuration Management
"""

import json
import yaml


class SimulationConfig:
    """
    Hierarchical configuration manager for simulations.
    
    Supports loading from files, merging configurations, and
    accessing nested parameters.
    """
    
    DEFAULT_CONFIG = {
        'environment': {
            'dimensions': (100, 100),
            'initial_state': {'resources': {}},
            'dynamics': 'default'
        },
        'agents': {
            'default_type': 'reactive',
            'count': 10,
            'communication_range': 50.0
        },
        'simulation': {
            'max_steps': 1000,
            'time_limit_seconds': 3600,
            'random_seed': None
        },
        'measurement': {
            'enabled': True,
            'sampling_rate': 1,
            'metrics': ['all']
        },
        'visualization': {
            'enabled': True,
            'output_format': 'png',
            'real_time': False
        }
    }
    
    def __init__(self, config_dict: Optional[Dict[str, Any]] = None,
                 config_file: Optional[str] = None):
        """
        Initialize configuration.
        
        Args:
            config_dict: Configuration dictionary
            config_file: Path to configuration file (JSON or YAML)
        """
        self.config = self.DEFAULT_CONFIG.copy()
        
        if config_file:
            self.load_from_file(config_file)
        
        if config_dict:
            self.merge(config_dict)
    
    def load_from_file(self, filepath: str) -> None:
        """
        Load configuration from file.
        
        Args:
            filepath: Path to JSON or YAML configuration file
        """
        with open(filepath, 'r') as f:
            if filepath.endswith('.yaml') or filepath.endswith('.yml'):
                loaded = yaml.safe_load(f)
            else:
                loaded = json.load(f)
        self.merge(loaded)
    
    def merge(self, other: Dict[str, Any]) -> None:
        """
        Merge another configuration into current.
        
        Args:
            other: Configuration dictionary to merge
        """
        self._deep_merge(self.config, other)
    
    def _deep_merge(self, base: Dict[str, Any], 
                    update: Dict[str, Any]) -> None:
        """Recursively merge dictionaries."""
        for key, value in update.items():
            if key in base and isinstance(base[key], dict) and isinstance(value, dict):
                self._deep_merge(base[key], value)
            else:
                base[key] = value
    
    def get(self, path: str, default: Any = None) -> Any:
        """
        Get configuration parameter by dot-separated path.
        
        Args:
            path: Dot-separated parameter path (e.g., 'environment.dimensions')
            default: Default value if path not found
            
        Returns:
            Configuration value or default
        """
        keys = path.split('.')
        value = self.config
        for key in keys:
            if isinstance(value, dict) and key in value:
                value = value[key]
            else:
                return default
        return value
    
    def set(self, path: str, value: Any) -> None:
        """
        Set configuration parameter by dot-separated path.
        
        Args:
            path: Dot-separated parameter path
            value: Value to set
        """
        keys = path.split('.')
        config = self.config
        for key in keys[:-1]:
            if key not in config:
                config[key] = {}
            config = config[key]
        config[keys[-1]] = value
```

### C.2.5 Example Simulations

The following example demonstrates a complete simulation setup with multiple agent types:

```python
"""
Example: Multi-Agent Simulation with Mixed Agent Types
"""

def create_sample_simulation():
    """
    Create a sample simulation with mixed agent types.
    
    Returns:
        Configured Environment instance
    """
    # Create configuration
    config = SimulationConfig({
        'environment': {
            'dimensions': (200, 200),
            'initial_state': {
                'resources': {'food': 100, 'water': 100},
                'obstacles': []
            }
        },
        'agents': {
            'count': 5
        },
        'simulation': {
            'max_steps': 100
        }
    })
    
    # Create environment
    env = Environment(config.config['environment'])
    
    # Create reactive agents with simple rules
    def seek_resources(perception):
        if 'resources' in perception.get('global_state', {}):
            return {'type': 'gather', 'params': {'resource': 'food'}}
        return None
    
    def avoid_obstacles(perception):
        if 'obstacles' in perception:
            return {'type': 'move', 'params': {'direction': 'away'}}
        return None
    
    for i in range(3):
        agent = ReactiveAgent(
            rules=[avoid_obstacles, seek_resources],
            config={'effort': 1.0}
        )
        agent.state.beliefs['position'] = (
            np.random.random() * 200,
            np.random.random() * 200
        )
        env.register_agent(agent)
    
    # Create deliberative agents
    for i in range(2):
        agent = DeliberativeAgent(
            initial_state=AgentState(
                goals=['maximize_resources', 'explore'],
                resources={'energy': 100.0}
            ),
            config={'effort': 1.5}
        )
        agent.state.beliefs['position'] = (
            np.random.random() * 200,
            np.random.random() * 200
        )
        env.register_agent(agent)
    
    return env


# Run simulation example
if __name__ == "__main__":
    env = create_sample_simulation()
    results = env.run(num_steps=50)
    print(f"Simulation completed: {len(results)} steps")
    print(f"Final agent count: {len(env.agents)}")
    print(f"Final resource state: {env.state.get('resources', {})}")
```



## C.3 Cost-Complexity Measurement

### C.3.1 Measurement Architecture

The measurement architecture provides systematic instrumentation for capturing runtime metrics that quantify both the operational costs and computational complexity of multi-agent simulations. This architecture implements a multi-tiered measurement strategy that collects data at the agent level, interaction level, and system level, enabling comprehensive analysis of cost-complexity relationships.

The measurement system is designed around three core principles: **minimal intrusion**, ensuring that measurement overhead does not significantly alter system behavior; **comprehensive coverage**, capturing all relevant cost and complexity dimensions; and **temporal fidelity**, preserving the temporal relationships between measurements for causal analysis [11].

The architecture comprises four primary components: the Metrics Collector, which aggregates raw measurements; the Cost Analyzer, which computes cost estimates from collected data; the Complexity Calculator, which derives complexity metrics; and the Report Generator, which produces structured output for further analysis.

```python
"""
Cost-Complexity Measurement Framework
"""

import time
import psutil
from collections import defaultdict
from statistics import mean, stdev
import numpy as np


class MetricsCollector:
    """
    Collects and aggregates runtime metrics from agent simulations.
    
    This class provides instrumentation hooks that can be inserted
    into simulation components to capture performance data.
    
    Attributes:
        measurements: Raw measurement data organized by category
        start_time: Collection start timestamp
        sampling_interval: Minimum time between samples
    """
    
    def __init__(self, sampling_interval: float = 0.1):
        """
        Initialize metrics collector.
        
        Args:
            sampling_interval: Minimum seconds between samples
        """
        self.sampling_interval = sampling_interval
        self.measurements: Dict[str, List[Dict[str, Any]]] = defaultdict(list)
        self.start_time: float = time.time()
        self._last_sample: Dict[str, float] = {}
        self._process = psutil.Process()
        
    def record(self, category: str, data: Dict[str, Any]) -> None:
        """
        Record a measurement in specified category.
        
        Args:
            category: Measurement category (e.g., 'agent', 'interaction')
            data: Measurement data dictionary
        """
        current_time = time.time()
        
        # Rate limiting
        if category in self._last_sample:
            if current_time - self._last_sample[category] < self.sampling_interval:
                return
        
        self._last_sample[category] = current_time
        
        entry = {
            'timestamp': current_time,
            'elapsed': current_time - self.start_time,
            'data': data
        }
        
        # Add system metrics
        entry['system'] = self._get_system_metrics()
        
        self.measurements[category].append(entry)
    
    def _get_system_metrics(self) -> Dict[str, float]:
        """Get current system resource usage."""
        try:
            memory_info = self._process.memory_info()
            return {
                'cpu_percent': self._process.cpu_percent(),
                'memory_mb': memory_info.rss / 1024 / 1024,
                'memory_percent': self._process.memory_percent()
            }
        except:
            return {'cpu_percent': 0, 'memory_mb': 0, 'memory_percent': 0}
    
    def get_measurements(self, category: Optional[str] = None) -> List[Dict[str, Any]]:
        """
        Retrieve measurements by category or all measurements.
        
        Args:
            category: Specific category or None for all
            
        Returns:
            List of measurement entries
        """
        if category:
            return self.measurements.get(category, [])
        
        all_measurements = []
        for cat, entries in self.measurements.items():
            for entry in entries:
                entry_copy = entry.copy()
                entry_copy['category'] = cat
                all_measurements.append(entry_copy)
        
        return sorted(all_measurements, key=lambda x: x['timestamp'])
    
    def clear(self, category: Optional[str] = None) -> None:
        """
        Clear measurements.
        
        Args:
            category: Specific category or None for all
        """
        if category:
            self.measurements[category] = []
        else:
            self.measurements.clear()
    
    def export(self, filepath: str, format: str = 'json') -> None:
        """
        Export measurements to file.
        
        Args:
            filepath: Output file path
            format: Export format ('json' or 'csv')
        """
        import json
        import csv
        
        measurements = self.get_measurements()
        
        if format == 'json':
            with open(filepath, 'w') as f:
                json.dump(measurements, f, indent=2, default=str)
        elif format == 'csv':
            if measurements:
                keys = set()
                for m in measurements:
                    keys.update(self._flatten_keys(m))
                
                with open(filepath, 'w', newline='') as f:
                    writer = csv.DictWriter(f, fieldnames=sorted(keys))
                    writer.writeheader()
                    for m in measurements:
                        writer.writerow(self._flatten(m))
    
    def _flatten_keys(self, d: Dict[str, Any], prefix: str = '') -> Set[str]:
        """Get all keys from nested dictionary."""
        keys = set()
        for k, v in d.items():
            new_key = f"{prefix}.{k}" if prefix else k
            if isinstance(v, dict):
                keys.update(self._flatten_keys(v, new_key))
            else:
                keys.add(new_key)
        return keys
    
    def _flatten(self, d: Dict[str, Any], prefix: str = '') -> Dict[str, Any]:
        """Flatten nested dictionary."""
        items = {}
        for k, v in d.items():
            new_key = f"{prefix}.{k}" if prefix else k
            if isinstance(v, dict):
                items.update(self._flatten(v, new_key))
            else:
                items[new_key] = v
        return items


class MeasurementDecorator:
    """
    Decorator for automatic function instrumentation.
    
    Wraps functions to automatically record execution metrics.
    """
    
    def __init__(self, collector: MetricsCollector, category: str):
        """
        Initialize decorator.
        
        Args:
            collector: MetricsCollector instance
            category: Measurement category
        """
        self.collector = collector
        self.category = category
    
    def __call__(self, func):
        """Decorate function with measurement."""
        def wrapper(*args, **kwargs):
            start_time = time.time()
            start_memory = self._get_memory_usage()
            
            try:
                result = func(*args, **kwargs)
                success = True
                error = None
            except Exception as e:
                result = None
                success = False
                error = str(e)
                raise
            finally:
                end_time = time.time()
                end_memory = self._get_memory_usage()
                
                self.collector.record(self.category, {
                    'function': func.__name__,
                    'duration_ms': (end_time - start_time) * 1000,
                    'memory_delta_mb': end_memory - start_memory,
                    'success': success,
                    'error': error,
                    'args_count': len(args),
                    'kwargs_keys': list(kwargs.keys())
                })
            
            return result
        
        return wrapper
    
    def _get_memory_usage(self) -> float:
        """Get current memory usage in MB."""
        try:
            process = psutil.Process()
            return process.memory_info().rss / 1024 / 1024
        except:
            return 0.0
```

### C.3.2 Cost Tracking

Cost tracking quantifies the resource expenditures associated with agent operations. The framework implements multiple cost models to capture different dimensions of operational expenditure.

```python
"""
Cost Tracking Components
"""


class CostModel:
    """
    Base class for cost estimation models.
    
    Cost models translate resource usage into comparable cost metrics.
    """
    
    def __init__(self, rates: Dict[str, float]):
        """
        Initialize cost model with rate parameters.
        
        Args:
            rates: Cost rates for different resource types
        """
        self.rates = rates
    
    def calculate(self, usage: Dict[str, float]) -> Dict[str, float]:
        """
        Calculate costs from resource usage.
        
        Args:
            usage: Resource usage quantities
            
        Returns:
            Cost breakdown by category
        """
        costs = {}
        for resource, amount in usage.items():
            rate = self.rates.get(resource, 0.0)
            costs[resource] = amount * rate
        costs['total'] = sum(costs.values())
        return costs


class ComputationalCostModel(CostModel):
    """
    Cost model for computational resources.
    
    Estimates costs based on CPU time, memory usage, and I/O operations.
    """
    
    DEFAULT_RATES = {
        'cpu_second': 0.0001,      # Cost per CPU second
        'memory_gb_hour': 0.005,   # Cost per GB-hour of memory
        'io_operation': 0.00001,   # Cost per I/O operation
        'network_mb': 0.01         # Cost per MB transferred
    }
    
    def __init__(self, rates: Optional[Dict[str, float]] = None):
        """Initialize with computational cost rates."""
        super().__init__(rates or self.DEFAULT_RATES)
    
    def calculate(self, usage: Dict[str, float]) -> Dict[str, float]:
        """
        Calculate computational costs.
        
        Args:
            usage: Dictionary with keys:
                - cpu_seconds: Total CPU time
                - memory_gb_hours: Memory usage over time
                - io_operations: Number of I/O operations
                - network_mb: Network data transferred
                
        Returns:
            Cost breakdown
        """
        return super().calculate(usage)


class AgentCostModel(CostModel):
    """
    Cost model for agent-specific operations.
    
    Captures costs associated with agent lifecycle and interactions.
    """
    
    DEFAULT_RATES = {
        'agent_creation': 0.001,      # Cost to create agent
        'agent_step': 0.0001,         # Cost per agent step
        'message_sent': 0.00001,      # Cost per message
        'state_update': 0.00005,      # Cost per state update
        'planning_operation': 0.001   # Cost for planning
    }
    
    def __init__(self, rates: Optional[Dict[str, float]] = None):
        """Initialize with agent cost rates."""
        super().__init__(rates or self.DEFAULT_RATES)


class CostTracker:
    """
    Tracks and aggregates costs across simulation execution.
    
    Integrates with MetricsCollector to compute costs from
    raw measurements.
    """
    
    def __init__(self, 
                 computational_model: Optional[CostModel] = None,
                 agent_model: Optional[CostModel] = None):
        """
        Initialize cost tracker with cost models.
        
        Args:
            computational_model: Model for computational costs
            agent_model: Model for agent operation costs
        """
        self.computational_model = computational_model or ComputationalCostModel()
        self.agent_model = agent_model or AgentCostModel()
        self.cost_history: List[Dict[str, Any]] = []
        self._accumulated: Dict[str, float] = defaultdict(float)
        
    def record_computational_cost(self, usage: Dict[str, float],
                                   timestamp: Optional[float] = None) -> Dict[str, float]:
        """
        Record computational cost from resource usage.
        
        Args:
            usage: Resource usage quantities
            timestamp: Optional timestamp
            
        Returns:
            Calculated costs
        """
        costs = self.computational_model.calculate(usage)
        entry = {
            'timestamp': timestamp or time.time(),
            'type': 'computational',
            'usage': usage,
            'costs': costs
        }
        self.cost_history.append(entry)
        
        for key, value in costs.items():
            self._accumulated[f"computational_{key}"] += value
        
        return costs
    
    def record_agent_cost(self, operation: str, count: int = 1,
                         timestamp: Optional[float] = None) -> float:
        """
        Record cost for agent operation.
        
        Args:
            operation: Operation type (must be in agent_model rates)
            count: Number of operations
            timestamp: Optional timestamp
            
        Returns:
            Total cost for operation
        """
        usage = {operation: count}
        costs = self.agent_model.calculate(usage)
        cost = costs.get(operation, 0.0)
        
        entry = {
            'timestamp': timestamp or time.time(),
            'type': 'agent',
            'operation': operation,
            'count': count,
            'cost': cost
        }
        self.cost_history.append(entry)
        self._accumulated[f"agent_{operation}"] += cost
        
        return cost
    
    def get_total_cost(self) -> float:
        """Get total accumulated cost."""
        return sum(self._accumulated.values())
    
    def get_cost_breakdown(self) -> Dict[str, float]:
        """Get cost breakdown by category."""
        return dict(self._accumulated)
    
    def get_cost_series(self) -> pd.DataFrame:
        """
        Get cost history as time series DataFrame.
        
        Returns:
            DataFrame with cost over time
        """
        import pandas as pd
        
        if not self.cost_history:
            return pd.DataFrame()
        
        data = []
        cumulative = 0.0
        for entry in sorted(self.cost_history, key=lambda x: x['timestamp']):
            if 'costs' in entry:
                cost = entry['costs'].get('total', 0.0)
            else:
                cost = entry.get('cost', 0.0)
            
            cumulative += cost
            data.append({
                'timestamp': entry['timestamp'],
                'cost': cost,
                'cumulative_cost': cumulative,
                'type': entry['type']
            })
        
        return pd.DataFrame(data)
```

### C.3.3 Complexity Metrics

Complexity metrics quantify the structural and behavioral complexity of multi-agent systems. The framework implements several complexity measures drawn from information theory and network science.

```python
"""
Complexity Measurement Components
"""

from scipy.stats import entropy
import networkx as nx


class ComplexityAnalyzer:
    """
    Analyzes system complexity using multiple metrics.
    
    Implements complexity measures from information theory,
    network science, and computational complexity theory.
    """
    
    def __init__(self):
        """Initialize complexity analyzer."""
        self.metric_history: List[Dict[str, Any]] = []
    
    def compute_entropy(self, distribution: np.ndarray) -> float:
        """
        Compute Shannon entropy of a distribution.
        
        Args:
            distribution: Probability distribution (sums to 1)
            
        Returns:
            Shannon entropy in bits
        """
        # Normalize distribution
        distribution = np.array(distribution)
        distribution = distribution[distribution > 0]  # Remove zeros
        distribution = distribution / distribution.sum()
        
        return entropy(distribution, base=2)
    
    def compute_state_entropy(self, states: List[Dict[str, Any]]) -> float:
        """
        Compute entropy over system states.
        
        Args:
            states: List of system state dictionaries
            
        Returns:
            Average state entropy
        """
        if not states:
            return 0.0
        
        # Count state occurrences
        state_counts = defaultdict(int)
        for state in states:
            # Create hashable state representation
            state_key = tuple(sorted(
                (k, tuple(v) if isinstance(v, list) else v)
                for k, v in state.items()
            ))
            state_counts[state_key] += 1
        
        # Compute entropy
        counts = np.array(list(state_counts.values()))
        probabilities = counts / counts.sum()
        
        return self.compute_entropy(probabilities)
    
    def compute_interaction_complexity(self, 
                                       interactions: List[Dict[str, Any]]) -> Dict[str, float]:
        """
        Compute complexity metrics for agent interactions.
        
        Args:
            interactions: List of interaction records
            
        Returns:
            Dictionary of complexity metrics
        """
        if not interactions:
            return {'network_density': 0, 'average_degree': 0, 'clustering': 0}
        
        # Build interaction graph
        G = nx.DiGraph()
        
        for interaction in interactions:
            sender = interaction.get('sender')
            recipient = interaction.get('recipient')
            if sender and recipient:
                if G.has_edge(sender, recipient):
                    G[sender][recipient]['weight'] += 1
                else:
                    G.add_edge(sender, recipient, weight=1)
        
        # Compute metrics
        n_nodes = G.number_of_nodes()
        n_edges = G.number_of_edges()
        
        metrics = {
            'network_density': nx.density(G) if n_nodes > 1 else 0,
            'average_degree': 2 * n_edges / n_nodes if n_nodes > 0 else 0,
            'clustering': nx.average_clustering(G.to_undirected()) if n_nodes > 0 else 0
        }
        
        if n_nodes > 0:
            try:
                metrics['centrality_variance'] = np.var(
                    list(nx.degree_centrality(G).values())
                )
            except:
                metrics['centrality_variance'] = 0.0
        
        return metrics
    
    def compute_behavioral_complexity(self, 
                                      action_history: List[Dict[str, Any]]) -> Dict[str, float]:
        """
        Compute complexity of agent behavior patterns.
        
        Args:
            action_history: List of action records
            
        Returns:
            Behavioral complexity metrics
        """
        if not action_history:
            return {'action_entropy': 0, 'sequence_complexity': 0}
        
        # Action type distribution
        action_types = [a.get('action', {}).get('type', 'unknown') 
                       for a in action_history]
        
        type_counts = defaultdict(int)
        for at in action_types:
            type_counts[at] += 1
        
        counts = np.array(list(type_counts.values()))
        probabilities = counts / counts.sum()
        action_entropy = self.compute_entropy(probabilities)
        
        # Sequence complexity (Lempel-Ziv-like)
        sequence_complexity = self._sequence_complexity(action_types)
        
        return {
            'action_entropy': action_entropy,
            'sequence_complexity': sequence_complexity,
            'unique_actions': len(type_counts),
            'total_actions': len(action_types)
        }
    
    def _sequence_complexity(self, sequence: List[str]) -> float:
        """
        Compute approximate sequence complexity.
        
        Args:
            sequence: List of symbols
            
        Returns:
            Normalized complexity score
        """
        if len(sequence) <= 1:
            return 0.0
        
        # Count unique subsequences
        subseq_counts = defaultdict(int)
        
        for length in range(1, min(len(sequence) // 2 + 1, 10)):
            for i in range(len(sequence) - length + 1):
                subseq = tuple(sequence[i:i+length])
                subseq_counts[subseq] += 1
        
        # Complexity is ratio of unique subsequences to total
        total_subseqs = sum(subseq_counts.values())
        unique_subseqs = len(subseq_counts)
        
        if total_subseqs == 0:
            return 0.0
        
        return unique_subseqs / total_subseqs
    
    def compute_system_complexity(self, environment: Environment) -> Dict[str, Any]:
        """
        Compute comprehensive system complexity metrics.
        
        Args:
            environment: Simulation environment
            
        Returns:
            Complete complexity analysis
        """
        # Extract state history
        states = [h['state'] for h in environment.history]
        
        # Extract interactions from history
        interactions = []
        for h in environment.history:
            if 'interactions' in h:
                interactions.extend(h['interactions'])
        
        # Extract action histories from agents
        all_actions = []
        for agent in environment.agents.values():
            all_actions.extend(agent.get_action_history())
        
        metrics = {
            'state_entropy': self.compute_state_entropy(states),
            'interaction_complexity': self.compute_interaction_complexity(interactions),
            'behavioral_complexity': self.compute_behavioral_complexity(all_actions),
            'agent_count': len(environment.agents),
            'time_steps': environment.time_step
        }
        
        self.metric_history.append({
            'timestamp': time.time(),
            'metrics': metrics
        })
        
        return metrics
```

### C.3.4 Reporting

The reporting system generates structured outputs that summarize cost and complexity analysis results.

```python
"""
Reporting Components
"""

import json
from datetime import datetime


class MeasurementReport:
    """
    Generates comprehensive measurement reports.
    
    Combines cost tracking and complexity analysis into
    unified reports suitable for documentation and analysis.
    """
    
    def __init__(self, 
                 cost_tracker: CostTracker,
                 complexity_analyzer: ComplexityAnalyzer):
        """
        Initialize report generator.
        
        Args:
            cost_tracker: CostTracker with recorded costs
            complexity_analyzer: ComplexityAnalyzer with metrics
        """
        self.cost_tracker = cost_tracker
        self.complexity_analyzer = complexity_analyzer
    
    def generate(self, environment: Environment) -> Dict[str, Any]:
        """
        Generate comprehensive measurement report.
        
        Args:
            environment: Simulation environment
            
        Returns:
            Complete measurement report
        """
        # Compute complexity metrics
        complexity = self.complexity_analyzer.compute_system_complexity(environment)
        
        # Get cost data
        cost_breakdown = self.cost_tracker.get_cost_breakdown()
        total_cost = self.cost_tracker.get_total_cost()
        cost_series = self.cost_tracker.get_cost_series()
        
        report = {
            'metadata': {
                'generated_at': datetime.now().isoformat(),
                'report_version': '1.0'
            },
            'simulation_summary': {
                'total_steps': environment.time_step,
                'agent_count': len(environment.agents),
                'duration_seconds': environment.history[-1]['timestamp'] - environment.history[0]['timestamp']
                    if len(environment.history) > 1 else 0
            },
            'cost_analysis': {
                'total_cost': total_cost,
                'breakdown': cost_breakdown,
                'cost_per_step': total_cost / max(environment.time_step, 1),
                'cost_per_agent': total_cost / max(len(environment.agents), 1)
            },
            'complexity_analysis': complexity,
            'cost_complexity_ratio': total_cost / (complexity.get('state_entropy', 1) + 0.001),
            'recommendations': self._generate_recommendations(complexity, cost_breakdown)
        }
        
        return report
    
    def _generate_recommendations(self, complexity: Dict[str, Any],
                                  costs: Dict[str, float]) -> List[str]:
        """Generate optimization recommendations."""
        recommendations = []
        
        # Check interaction complexity
        ic = complexity.get('interaction_complexity', {})
        if ic.get('network_density', 0) > 0.8:
            recommendations.append(
                "High interaction density detected. Consider reducing communication frequency."
            )
        
        # Check behavioral complexity
        bc = complexity.get('behavioral_complexity', {})
        if bc.get('action_entropy', 0) > 3.0:
            recommendations.append(
                "High behavioral diversity may indicate coordination issues."
            )
        
        # Check costs
        comp_cost = costs.get('computational_total', 0)
        if comp_cost > 1.0:  # Threshold
            recommendations.append(
                "Computational costs are elevated. Consider optimization strategies."
            )
        
        return recommendations
    
    def export_json(self, filepath: str, environment: Environment) -> None:
        """
        Export report as JSON.
        
        Args:
            filepath: Output file path
            environment: Simulation environment
        """
        report = self.generate(environment)
        with open(filepath, 'w') as f:
            json.dump(report, f, indent=2, default=str)
    
    def export_markdown(self, filepath: str, environment: Environment) -> None:
        """
        Export report as Markdown.
        
        Args:
            filepath: Output file path
            environment: Simulation environment
        """
        report = self.generate(environment)
        
        with open(filepath, 'w') as f:
            f.write("# Measurement Report\n\n")
            f.write(f"Generated: {report['metadata']['generated_at']}\n\n")
            
            f.write("## Simulation Summary\n\n")
            for key, value in report['simulation_summary'].items():
                f.write(f"- **{key}**: {value}\n")
            
            f.write("\n## Cost Analysis\n\n")
            f.write(f"**Total Cost**: ${report['cost_analysis']['total_cost']:.6f}\n\n")
            f.write("### Cost Breakdown\n\n")
            for key, value in report['cost_analysis']['breakdown'].items():
                f.write(f"- {key}: ${value:.6f}\n")
            
            f.write("\n## Complexity Analysis\n\n")
            f.write(f"```json\n{json.dumps(report['complexity_analysis'], indent=2)}\n```\n")
            
            f.write("\n## Recommendations\n\n")
            for rec in report['recommendations']:
                f.write(f"- {rec}\n")
```

### C.3.5 Example Measurements

The following example demonstrates integrated cost and complexity measurement:

```python
"""
Example: Integrated Cost-Complexity Measurement
"""

def run_measured_simulation():
    """
    Run simulation with full measurement instrumentation.
    
    Returns:
        Tuple of (environment, report)
    """
    # Create metrics collector
    collector = MetricsCollector(sampling_interval=0.5)
    
    # Create cost tracker
    cost_tracker = CostTracker()
    
    # Create complexity analyzer
    complexity_analyzer = ComplexityAnalyzer()
    
    # Create environment
    env = create_sample_simulation()
    
    # Instrument agent methods
    decorator = MeasurementDecorator(collector, 'agent_execution')
    
    for agent in env.agents.values():
        agent.decide = decorator(agent.decide)
        agent.act = decorator(agent.act)
    
    # Run simulation with measurement
    for step in range(50):
        result = env.step()
        
        # Record costs
        cost_tracker.record_agent_cost('agent_step', 
                                       count=len(env.agents))
        
        # Record computational cost
        cost_tracker.record_computational_cost({
            'cpu_seconds': 0.01 * len(env.agents),
            'memory_gb_hours': 0.001
        })
    
    # Generate report
    report_gen = MeasurementReport(cost_tracker, complexity_analyzer)
    report = report_gen.generate(env)
    
    # Export
    report_gen.export_json('measurement_report.json', env)
    
    return env, report


# Example usage
if __name__ == "__main__":
    env, report = run_measured_simulation()
    print(f"Total cost: ${report['cost_analysis']['total_cost']:.6f}")
    print(f"State entropy: {report['complexity_analysis']['state_entropy']:.4f}")
    print(f"Recommendations: {len(report['recommendations'])}")
```



## C.4 Visualization Utilities

### C.4.1 Behavior Visualization

Behavior visualization transforms agent action sequences and state trajectories into interpretable graphical representations. The framework provides utilities for visualizing agent movement patterns, action distributions, and interaction networks.

```python
"""
Visualization Utilities for Agent Simulations
"""

import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
from matplotlib.animation import FuncAnimation
import seaborn as sns
import networkx as nx
from typing import List, Tuple, Optional
import numpy as np
import pandas as pd

# Set default style
sns.set_style("whitegrid")
plt.rcParams['figure.figsize'] = (12, 8)
plt.rcParams['font.size'] = 10


class BehaviorVisualizer:
    """
    Visualizes agent behaviors and movement patterns.
    
    Provides methods for creating static and animated visualizations
    of agent trajectories, action sequences, and behavioral patterns.
    """
    
    def __init__(self, figsize: Tuple[int, int] = (12, 8)):
        """
        Initialize behavior visualizer.
        
        Args:
            figsize: Default figure size for plots
        """
        self.figsize = figsize
        self.color_palette = sns.color_palette("husl", 20)
    
    def plot_agent_trajectories(self, 
                                environment: Environment,
                                agent_ids: Optional[List[str]] = None,
                                show_environment: bool = True) -> plt.Figure:
        """
        Plot agent movement trajectories in 2D space.
        
        Args:
            environment: Simulation environment
            agent_ids: Specific agents to plot (None for all)
            show_environment: Whether to show environment boundaries
            
        Returns:
            Matplotlib figure
        """
        fig, ax = plt.subplots(figsize=self.figsize)
        
        # Get agent list
        if agent_ids is None:
            agents = list(environment.agents.values())
        else:
            agents = [environment.agents[aid] for aid in agent_ids 
                     if aid in environment.agents]
        
        # Extract position history from agent memory
        for i, agent in enumerate(agents):
            positions = []
            for obs in agent.state.memory:
                if 'position' in obs:
                    positions.append(obs['position'])
            
            if len(positions) > 1:
                x = [p[0] for p in positions]
                y = [p[1] for p in positions]
                
                color = self.color_palette[i % len(self.color_palette)]
                
                # Plot trajectory
                ax.plot(x, y, '-', alpha=0.5, color=color, 
                       label=f"Agent {agent.agent_id[:8]}")
                
                # Mark start and end
                ax.plot(x[0], y[0], 'o', color=color, markersize=8)
                ax.plot(x[-1], y[-1], 's', color=color, markersize=8)
        
        # Show environment boundaries
        if show_environment:
            dims = environment.dimensions
            rect = mpatches.Rectangle((0, 0), dims[0], dims[1],
                                      linewidth=2, edgecolor='black',
                                      facecolor='none', linestyle='--')
            ax.add_patch(rect)
        
        ax.set_xlabel('X Position')
        ax.set_ylabel('Y Position')
        ax.set_title('Agent Movement Trajectories')
        ax.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
        ax.set_aspect('equal')
        
        plt.tight_layout()
        return fig
    
    def plot_action_distribution(self, 
                                  environment: Environment,
                                  agent_type: Optional[str] = None) -> plt.Figure:
        """
        Plot distribution of action types across agents.
        
        Args:
            environment: Simulation environment
            agent_type: Filter by agent type (None for all)
            
        Returns:
            Matplotlib figure
        """
        fig, ax = plt.subplots(figsize=self.figsize)
        
        # Collect actions
        actions = []
        for agent in environment.agents.values():
            if agent_type is None or agent.agent_type == agent_type:
                for record in agent.get_action_history():
                    action_type = record.get('action', {}).get('type', 'unknown')
                    actions.append(action_type)
        
        if actions:
            # Count actions
            action_counts = pd.Series(actions).value_counts()
            
            # Plot
            action_counts.plot(kind='bar', ax=ax, color='steelblue')
            ax.set_xlabel('Action Type')
            ax.set_ylabel('Count')
            ax.set_title(f'Action Distribution' + 
                        (f' ({agent_type})' if agent_type else ''))
            plt.xticks(rotation=45, ha='right')
        
        plt.tight_layout()
        return fig
    
    def plot_behavior_timeline(self, 
                               environment: Environment,
                               agent_id: str) -> plt.Figure:
        """
        Plot behavior timeline for a specific agent.
        
        Args:
            environment: Simulation environment
            agent_id: Agent identifier
            
        Returns:
            Matplotlib figure
        """
        fig, ax = plt.subplots(figsize=self.figsize)
        
        if agent_id not in environment.agents:
            ax.text(0.5, 0.5, f"Agent {agent_id} not found",
                   ha='center', va='center', transform=ax.transAxes)
            return fig
        
        agent = environment.agents[agent_id]
        history = agent.get_action_history()
        
        if not history:
            ax.text(0.5, 0.5, "No action history",
                   ha='center', va='center', transform=ax.transAxes)
            return fig
        
        # Extract timeline data
        timestamps = []
        action_types = []
        success_rates = []
        
        for record in history:
            timestamps.append(record['timestamp'])
            action_types.append(record['action'].get('type', 'unknown'))
            success_rates.append(1 if record['outcome'].get('success', False) else 0)
        
        # Create timeline plot
        unique_actions = list(set(action_types))
        action_colors = {a: self.color_palette[i % len(self.color_palette)]
                        for i, a in enumerate(unique_actions)}
        
        for i, (ts, at) in enumerate(zip(timestamps, action_types)):
            ax.scatter(ts, i, c=[action_colors[at]], s=50, alpha=0.7)
        
        # Add legend
        legend_elements = [mpatches.Patch(color=action_colors[a], label=a)
                          for a in unique_actions]
        ax.legend(handles=legend_elements, loc='upper left')
        
        ax.set_xlabel('Time')
        ax.set_ylabel('Action Sequence')
        ax.set_title(f'Behavior Timeline: Agent {agent_id[:8]}')
        
        plt.tight_layout()
        return fig
    
    def create_animation(self,
                        environment: Environment,
                        output_path: str,
                        fps: int = 5) -> None:
        """
        Create animated visualization of agent movements.
        
        Args:
            environment: Simulation environment
            output_path: Output file path (GIF or MP4)
            fps: Frames per second
        """
        fig, ax = plt.subplots(figsize=self.figsize)
        
        dims = environment.dimensions
        ax.set_xlim(0, dims[0])
        ax.set_ylim(0, dims[1])
        ax.set_aspect('equal')
        
        # Initialize scatter plot for agents
        agents = list(environment.agents.values())
        scatter = ax.scatter([], [], s=100, c=range(len(agents)), 
                           cmap='tab10')
        
        # Add labels
        labels = [ax.text(0, 0, f"{a.agent_id[:4]}", fontsize=8)
                 for a in agents]
        
        def init():
            scatter.set_offsets(np.empty((0, 2)))
            return [scatter] + labels
        
        def update(frame):
            # Get positions at this frame
            positions = []
            for i, agent in enumerate(agents):
                if frame < len(agent.state.memory):
                    pos = agent.state.memory[frame].get('position', (0, 0))
                else:
                    pos = agent.state.beliefs.get('position', (0, 0))
                positions.append(pos)
                labels[i].set_position((pos[0] + 2, pos[1] + 2))
            
            scatter.set_offsets(positions)
            return [scatter] + labels
        
        anim = FuncAnimation(fig, update, init_func=init,
                            frames=environment.time_step,
                            interval=1000//fps, blit=True)
        
        anim.save(output_path, writer='pillow', fps=fps)
        plt.close()
```

### C.4.2 Cost Visualization

Cost visualization utilities transform cost tracking data into informative charts and graphs that reveal expenditure patterns and trends.

```python
"""
Cost Visualization Components
"""


class CostVisualizer:
    """
    Visualizes cost tracking data.
    
    Creates charts and graphs showing cost breakdowns,
    temporal trends, and comparative analyses.
    """
    
    def __init__(self, figsize: Tuple[int, int] = (12, 8)):
        """
        Initialize cost visualizer.
        
        Args:
            figsize: Default figure size
        """
        self.figsize = figsize
    
    def plot_cost_over_time(self, 
                           cost_tracker: CostTracker,
                           cumulative: bool = True) -> plt.Figure:
        """
        Plot cost evolution over simulation time.
        
        Args:
            cost_tracker: CostTracker with recorded costs
            cumulative: Show cumulative vs. incremental costs
            
        Returns:
            Matplotlib figure
        """
        fig, ax = plt.subplots(figsize=self.figsize)
        
        cost_series = cost_tracker.get_cost_series()
        
        if cost_series.empty:
            ax.text(0.5, 0.5, "No cost data available",
                   ha='center', va='center', transform=ax.transAxes)
            return fig
        
        if cumulative:
            ax.plot(cost_series['timestamp'], cost_series['cumulative_cost'],
                   'b-', linewidth=2, label='Cumulative Cost')
            ax.set_ylabel('Cumulative Cost ($)')
        else:
            ax.bar(cost_series['timestamp'], cost_series['cost'],
                  alpha=0.7, label='Step Cost')
            ax.set_ylabel('Cost per Step ($)')
        
        ax.set_xlabel('Time')
        ax.set_title('Cost Evolution Over Time')
        ax.legend()
        ax.grid(True, alpha=0.3)
        
        plt.tight_layout()
        return fig
    
    def plot_cost_breakdown(self, 
                           cost_tracker: CostTracker) -> plt.Figure:
        """
        Create pie chart of cost breakdown by category.
        
        Args:
            cost_tracker: CostTracker with recorded costs
            
        Returns:
            Matplotlib figure
        """
        fig, (ax1, ax2) = plt.subplots(1, 2, figsize=self.figsize)
        
        breakdown = cost_tracker.get_cost_breakdown()
        
        if not breakdown:
            ax1.text(0.5, 0.5, "No cost data",
                    ha='center', va='center', transform=ax1.transAxes)
            return fig
        
        # Separate computational and agent costs
        comp_costs = {k: v for k, v in breakdown.items() 
                     if k.startswith('computational_')}
        agent_costs = {k: v for k, v in breakdown.items() 
                      if k.startswith('agent_')}
        
        # Plot computational costs
        if comp_costs:
            labels = [k.replace('computational_', '') for k in comp_costs.keys()]
            values = list(comp_costs.values())
            ax1.pie(values, labels=labels, autopct='%1.1f%%', startangle=90)
            ax1.set_title('Computational Costs')
        
        # Plot agent costs
        if agent_costs:
            labels = [k.replace('agent_', '') for k in agent_costs.keys()]
            values = list(agent_costs.values())
            ax2.pie(values, labels=labels, autopct='%1.1f%%', startangle=90)
            ax2.set_title('Agent Operation Costs')
        
        plt.tight_layout()
        return fig
    
    def plot_cost_complexity_scatter(self,
                                     cost_tracker: CostTracker,
                                     complexity_analyzer: ComplexityAnalyzer,
                                     environment: Environment) -> plt.Figure:
        """
        Create scatter plot of cost vs. complexity metrics.
        
        Args:
            cost_tracker: CostTracker with costs
            complexity_analyzer: ComplexityAnalyzer with metrics
            environment: Simulation environment
            
        Returns:
            Matplotlib figure
        """
        fig, ax = plt.subplots(figsize=self.figsize)
        
        # Get complexity metrics over time
        metrics = complexity_analyzer.metric_history
        
        if not metrics:
            ax.text(0.5, 0.5, "No complexity data",
                   ha='center', va='center', transform=ax.transAxes)
            return fig
        
        # Extract data points
        complexities = [m['metrics'].get('state_entropy', 0) for m in metrics]
        
        # Get corresponding costs
        cost_series = cost_tracker.get_cost_series()
        costs = []
        for i, m in enumerate(metrics):
            if i < len(cost_series):
                costs.append(cost_series.iloc[i]['cumulative_cost'])
            else:
                costs.append(0)
        
        # Create scatter plot
        scatter = ax.scatter(complexities, costs, c=range(len(complexities)),
                           cmap='viridis', s=100, alpha=0.6)
        
        # Add colorbar for time progression
        cbar = plt.colorbar(scatter, ax=ax)
        cbar.set_label('Time Step')
        
        ax.set_xlabel('State Entropy (Complexity)')
        ax.set_ylabel('Cumulative Cost ($)')
        ax.set_title('Cost-Complexity Relationship')
        ax.grid(True, alpha=0.3)
        
        plt.tight_layout()
        return fig
```

### C.4.3 Performance Dashboards

Performance dashboards provide comprehensive visual summaries of simulation results, combining multiple visualization types into unified displays.

```python
"""
Performance Dashboard Components
"""


class PerformanceDashboard:
    """
    Creates comprehensive performance dashboards.
    
    Combines multiple visualizations into unified displays
    for simulation analysis.
    """
    
    def __init__(self):
        """Initialize dashboard generator."""
        self.behavior_viz = BehaviorVisualizer()
        self.cost_viz = CostVisualizer()
    
    def create_full_dashboard(self,
                             environment: Environment,
                             cost_tracker: CostTracker,
                             complexity_analyzer: ComplexityAnalyzer,
                             output_path: str) -> None:
        """
        Create comprehensive dashboard with all visualizations.
        
        Args:
            environment: Simulation environment
            cost_tracker: CostTracker with costs
            complexity_analyzer: ComplexityAnalyzer with metrics
            output_path: Output file path
        """
        # Create figure with subplots
        fig = plt.figure(figsize=(20, 16))
        
        # Define grid layout
        gs = fig.add_gridspec(3, 3, hspace=0.3, wspace=0.3)
        
        # 1. Agent trajectories
        ax1 = fig.add_subplot(gs[0, :2])
        self._plot_trajectories_on_axis(environment, ax1)
        
        # 2. Agent count over time
        ax2 = fig.add_subplot(gs[0, 2])
        self._plot_agent_count(environment, ax2)
        
        # 3. Cost over time
        ax3 = fig.add_subplot(gs[1, :2])
        self._plot_cost_on_axis(cost_tracker, ax3)
        
        # 4. Cost breakdown
        ax4 = fig.add_subplot(gs[1, 2])
        self._plot_cost_breakdown_on_axis(cost_tracker, ax4)
        
        # 5. Action distribution
        ax5 = fig.add_subplot(gs[2, 0])
        self._plot_action_distribution_on_axis(environment, ax5)
        
        # 6. Complexity metrics
        ax6 = fig.add_subplot(gs[2, 1])
        self._plot_complexity_on_axis(complexity_analyzer, ax6)
        
        # 7. Cost-complexity scatter
        ax7 = fig.add_subplot(gs[2, 2])
        self._plot_cost_complexity_on_axis(cost_tracker, complexity_analyzer, ax7)
        
        # Add title
        fig.suptitle('Agent Simulation Performance Dashboard', 
                    fontsize=16, fontweight='bold')
        
        # Save
        plt.savefig(output_path, dpi=150, bbox_inches='tight')
        plt.close()
    
    def _plot_trajectories_on_axis(self, environment: Environment, ax) -> None:
        """Plot agent trajectories on given axis."""
        for i, agent in enumerate(environment.agents.values()):
            positions = [obs.get('position', (0, 0)) 
                        for obs in agent.state.memory if 'position' in obs]
            if len(positions) > 1:
                x = [p[0] for p in positions]
                y = [p[1] for p in positions]
                ax.plot(x, y, '-', alpha=0.5, label=f"Agent {i}")
        
        ax.set_xlabel('X Position')
        ax.set_ylabel('Y Position')
        ax.set_title('Agent Trajectories')
        ax.legend(fontsize=8)
    
    def _plot_agent_count(self, environment: Environment, ax) -> None:
        """Plot agent count over time."""
        counts = [h.get('agent_count', 0) for h in environment.history]
        steps = range(len(counts))
        ax.plot(steps, counts, 'b-', linewidth=2)
        ax.set_xlabel('Time Step')
        ax.set_ylabel('Agent Count')
        ax.set_title('Agent Population')
        ax.grid(True, alpha=0.3)
    
    def _plot_cost_on_axis(self, cost_tracker: CostTracker, ax) -> None:
        """Plot cost over time on given axis."""
        cost_series = cost_tracker.get_cost_series()
        if not cost_series.empty:
            ax.plot(cost_series['timestamp'], cost_series['cumulative_cost'],
                   'g-', linewidth=2)
        ax.set_xlabel('Time')
        ax.set_ylabel('Cumulative Cost ($)')
        ax.set_title('Cost Evolution')
        ax.grid(True, alpha=0.3)
    
    def _plot_cost_breakdown_on_axis(self, cost_tracker: CostTracker, ax) -> None:
        """Plot cost breakdown on given axis."""
        breakdown = cost_tracker.get_cost_breakdown()
        if breakdown:
            comp_total = sum(v for k, v in breakdown.items() 
                           if k.startswith('computational_'))
            agent_total = sum(v for k, v in breakdown.items() 
                            if k.startswith('agent_'))
            
            ax.bar(['Computational', 'Agent'], [comp_total, agent_total],
                  color=['steelblue', 'coral'])
            ax.set_ylabel('Cost ($)')
            ax.set_title('Cost Breakdown')
    
    def _plot_action_distribution_on_axis(self, environment: Environment, ax) -> None:
        """Plot action distribution on given axis."""
        actions = []
        for agent in environment.agents.values():
            for record in agent.get_action_history():
                action_type = record.get('action', {}).get('type', 'unknown')
                actions.append(action_type)
        
        if actions:
            action_counts = pd.Series(actions).value_counts()
            action_counts.plot(kind='bar', ax=ax, color='steelblue')
            ax.set_xlabel('Action Type')
            ax.set_ylabel('Count')
            ax.set_title('Action Distribution')
            plt.setp(ax.xaxis.get_majorticklabels(), rotation=45, ha='right')
    
    def _plot_complexity_on_axis(self, complexity_analyzer: ComplexityAnalyzer, ax) -> None:
        """Plot complexity metrics on given axis."""
        metrics = complexity_analyzer.metric_history
        if metrics:
            entropies = [m['metrics'].get('state_entropy', 0) for m in metrics]
            ax.plot(entropies, 'purple', linewidth=2)
            ax.set_xlabel('Time Step')
            ax.set_ylabel('State Entropy')
            ax.set_title('Complexity Over Time')
            ax.grid(True, alpha=0.3)
    
    def _plot_cost_complexity_on_axis(self, cost_tracker: CostTracker,
                                     complexity_analyzer: ComplexityAnalyzer, ax) -> None:
        """Plot cost-complexity scatter on given axis."""
        metrics = complexity_analyzer.metric_history
        if metrics:
            complexities = [m['metrics'].get('state_entropy', 0) for m in metrics]
            cost_series = cost_tracker.get_cost_series()
            costs = [cost_series.iloc[i]['cumulative_cost'] 
                    if i < len(cost_series) else 0 
                    for i in range(len(complexities))]
            
            ax.scatter(complexities, costs, alpha=0.6)
            ax.set_xlabel('Complexity')
            ax.set_ylabel('Cost ($)')
            ax.set_title('Cost vs. Complexity')
```

### C.4.4 Export Formats

The framework supports exporting visualizations in multiple formats for integration with documentation and presentation tools.

```python
"""
Export Format Utilities
"""


class VisualizationExporter:
    """
    Exports visualizations in multiple formats.
    
    Supports static image formats, interactive HTML, and
    data export for external visualization tools.
    """
    
    SUPPORTED_FORMATS = ['png', 'pdf', 'svg', 'html', 'json']
    
    def __init__(self, output_dir: str = './output'):
        """
        Initialize exporter.
        
        Args:
            output_dir: Default output directory
        """
        self.output_dir = output_dir
        import os
        os.makedirs(output_dir, exist_ok=True)
    
    def export_figure(self, fig: plt.Figure, 
                     filename: str,
                     formats: List[str] = ['png']) -> List[str]:
        """
        Export figure to specified formats.
        
        Args:
            fig: Matplotlib figure
            filename: Base filename (without extension)
            formats: List of export formats
            
        Returns:
            List of exported file paths
        """
        import os
        
        exported = []
        for fmt in formats:
            if fmt in ['png', 'pdf', 'svg']:
                filepath = os.path.join(self.output_dir, f"{filename}.{fmt}")
                fig.savefig(filepath, dpi=150, bbox_inches='tight',
                           format=fmt)
                exported.append(filepath)
            elif fmt == 'html':
                filepath = self._export_html(fig, filename)
                exported.append(filepath)
        
        return exported
    
    def _export_html(self, fig: plt.Figure, filename: str) -> str:
        """Export figure as interactive HTML using mpld3."""
        import os
        try:
            import mpld3
            filepath = os.path.join(self.output_dir, f"{filename}.html")
            html = mpld3.fig_to_html(fig)
            with open(filepath, 'w') as f:
                f.write(html)
            return filepath
        except ImportError:
            # Fallback: save as PNG with HTML wrapper
            filepath = os.path.join(self.output_dir, f"{filename}.html")
            png_path = os.path.join(self.output_dir, f"{filename}.png")
            fig.savefig(png_path, dpi=150, bbox_inches='tight')
            
            html = f"""
            <html>
            <body>
                <img src="{filename}.png" />
            </body>
            </html>
            """
            with open(filepath, 'w') as f:
                f.write(html)
            return filepath
    
    def export_data(self, data: Dict[str, Any], 
                   filename: str) -> str:
        """
        Export raw data for external visualization.
        
        Args:
            data: Data dictionary
            filename: Output filename
            
        Returns:
            Output file path
        """
        import os
        import json
        
        filepath = os.path.join(self.output_dir, f"{filename}.json")
        with open(filepath, 'w') as f:
            json.dump(data, f, indent=2, default=str)
        
        return filepath
```

### C.4.5 Example Visualization Code

```python
"""
Example: Complete Visualization Pipeline
"""

def create_visualization_suite(environment: Environment,
                               cost_tracker: CostTracker,
                               complexity_analyzer: ComplexityAnalyzer,
                               output_dir: str = './visualizations') -> List[str]:
    """
    Create complete visualization suite for simulation.
    
    Args:
        environment: Simulation environment
        cost_tracker: CostTracker with costs
        complexity_analyzer: ComplexityAnalyzer with metrics
        output_dir: Output directory
        
    Returns:
        List of generated file paths
    """
    import os
    os.makedirs(output_dir, exist_ok=True)
    
    generated_files = []
    exporter = VisualizationExporter(output_dir)
    
    # 1. Behavior visualizations
    behavior_viz = BehaviorVisualizer()
    
    fig = behavior_viz.plot_agent_trajectories(environment)
    files = exporter.export_figure(fig, 'trajectories', ['png', 'pdf'])
    generated_files.extend(files)
    plt.close(fig)
    
    fig = behavior_viz.plot_action_distribution(environment)
    files = exporter.export_figure(fig, 'action_distribution', ['png'])
    generated_files.extend(files)
    plt.close(fig)
    
    # 2. Cost visualizations
    cost_viz = CostVisualizer()
    
    fig = cost_viz.plot_cost_over_time(cost_tracker, cumulative=True)
    files = exporter.export_figure(fig, 'cost_over_time', ['png', 'pdf'])
    generated_files.extend(files)
    plt.close(fig)
    
    fig = cost_viz.plot_cost_breakdown(cost_tracker)
    files = exporter.export_figure(fig, 'cost_breakdown', ['png'])
    generated_files.extend(files)
    plt.close(fig)
    
    # 3. Dashboard
    dashboard = PerformanceDashboard()
    dashboard.create_full_dashboard(environment, cost_tracker,
                                   complexity_analyzer,
                                   os.path.join(output_dir, 'dashboard.png'))
    generated_files.append(os.path.join(output_dir, 'dashboard.png'))
    
    # 4. Export raw data
    report = MeasurementReport(cost_tracker, complexity_analyzer)
    data = report.generate(environment)
    data_file = exporter.export_data(data, 'measurement_data')
    generated_files.append(data_file)
    
    return generated_files


# Example usage
if __name__ == "__main__":
    # Run simulation
    env, report = run_measured_simulation()
    
    # Create visualizations
    files = create_visualization_suite(env, CostTracker(), 
                                       ComplexityAnalyzer())
    print(f"Generated {len(files)} visualization files")
```



## C.5 Usage Examples

### C.5.1 Basic Simulation Example

The following example demonstrates the fundamental workflow for creating and running a basic agent simulation using the framework:

```python
"""
Basic Simulation Example
"""

from agent_simulation_framework import (
    Agent, AgentState, Environment, SimulationConfig,
    ReactiveAgent, DeliberativeAgent
)
import numpy as np


def main():
    """Run basic simulation example."""
    
    # Step 1: Configure simulation
    config = SimulationConfig({
        'environment': {
            'dimensions': (100, 100),
            'initial_state': {
                'resources': {'food': 50, 'water': 50}
            }
        },
        'simulation': {
            'max_steps': 100
        }
    })
    
    # Step 2: Create environment
    env = Environment(config.config['environment'])
    
    # Step 3: Define agent behaviors
    def resource_seeking_behavior(perception):
        """Simple behavior that seeks resources."""
        resources = perception.get('global_state', {}).get('resources', {})
        if resources.get('food', 0) > 0:
            return {'type': 'gather', 'params': {'resource': 'food'}}
        return {'type': 'explore', 'params': {}}
    
    # Step 4: Create and register agents
    for i in range(5):
        if i < 3:
            # Reactive agents
            agent = ReactiveAgent(
                rules=[resource_seeking_behavior],
                config={'effort': 1.0}
            )
        else:
            # Deliberative agents
            agent = DeliberativeAgent(
                initial_state=AgentState(
                    goals=['gather_resources', 'explore'],
                    resources={'energy': 100}
                )
            )
        
        # Set initial position
        agent.state.beliefs['position'] = (
            np.random.random() * 100,
            np.random.random() * 100
        )
        
        env.register_agent(agent)
    
    # Step 5: Run simulation
    print("Starting simulation...")
    results = env.run(num_steps=50)
    
    # Step 6: Analyze results
    print(f"Simulation completed: {len(results)} steps")
    print(f"Final agent count: {len(env.agents)}")
    print(f"Final resources: {env.state.get('resources', {})}")
    
    # Print agent statistics
    for agent_id, agent in env.agents.items():
        history = agent.get_action_history()
        print(f"Agent {agent_id[:8]}: {len(history)} actions")


if __name__ == "__main__":
    main()
```

### C.5.2 Cost Measurement Example

This example demonstrates how to instrument a simulation for comprehensive cost tracking:

```python
"""
Cost Measurement Example
"""

from agent_simulation_framework import (
    Environment, CostTracker, ComplexityAnalyzer,
    MeasurementReport, MetricsCollector, MeasurementDecorator
)


def main():
    """Run simulation with cost measurement."""
    
    # Create measurement infrastructure
    collector = MetricsCollector(sampling_interval=0.5)
    cost_tracker = CostTracker()
    complexity_analyzer = ComplexityAnalyzer()
    
    # Create and configure environment
    env = create_sample_simulation()
    
    # Instrument agent methods
    decorator = MeasurementDecorator(collector, 'agent_operations')
    for agent in env.agents.values():
        original_decide = agent.decide
        original_act = agent.act
        
        agent.decide = decorator(original_decide)
        agent.act = decorator(original_act)
    
    # Run simulation with measurement
    print("Running measured simulation...")
    for step in range(100):
        # Execute simulation step
        result = env.step()
        
        # Record costs
        cost_tracker.record_agent_cost(
            'agent_step', 
            count=len(env.agents)
        )
        
        # Record message costs if messages were exchanged
        if result.get('messages_exchanged', 0) > 0:
            cost_tracker.record_agent_cost(
                'message_sent',
                count=result['messages_exchanged']
            )
        
        # Record computational costs (simulated)
        cost_tracker.record_computational_cost({
            'cpu_seconds': 0.01 * len(env.agents),
            'memory_gb_hours': 0.001
        })
        
        # Periodic complexity analysis
        if step % 10 == 0:
            complexity_analyzer.compute_system_complexity(env)
    
    # Generate and export report
    report_gen = MeasurementReport(cost_tracker, complexity_analyzer)
    report = report_gen.generate(env)
    
    # Print summary
    print("\n=== Cost Analysis ===")
    print(f"Total cost: ${report['cost_analysis']['total_cost']:.6f}")
    print(f"Cost per step: ${report['cost_analysis']['cost_per_step']:.6f}")
    print(f"Cost per agent: ${report['cost_analysis']['cost_per_agent']:.6f}")
    
    print("\n=== Complexity Analysis ===")
    print(f"State entropy: {report['complexity_analysis']['state_entropy']:.4f}")
    
    print("\n=== Recommendations ===")
    for rec in report['recommendations']:
        print(f"- {rec}")
    
    # Export report
    report_gen.export_json('cost_report.json', env)
    report_gen.export_markdown('cost_report.md', env)
    print("\nReports exported to cost_report.json and cost_report.md")


if __name__ == "__main__":
    main()
```

### C.5.3 Visualization Example

This example shows how to generate visualizations from simulation data:

```python
"""
Visualization Example
"""

from agent_simulation_framework import (
    Environment, CostTracker, ComplexityAnalyzer,
    BehaviorVisualizer, CostVisualizer, PerformanceDashboard,
    VisualizationExporter
)
import matplotlib.pyplot as plt


def main():
    """Generate visualizations from simulation."""
    
    # Run simulation and collect data
    env = create_sample_simulation()
    cost_tracker = CostTracker()
    complexity_analyzer = ComplexityAnalyzer()
    
    # Simulate with data collection
    for step in range(50):
        env.step()
        cost_tracker.record_agent_cost('agent_step', len(env.agents))
        if step % 5 == 0:
            complexity_analyzer.compute_system_complexity(env)
    
    # Create visualizations
    print("Generating visualizations...")
    
    # 1. Behavior visualizations
    behavior_viz = BehaviorVisualizer()
    
    fig = behavior_viz.plot_agent_trajectories(env)
    fig.savefig('trajectories.png', dpi=150, bbox_inches='tight')
    plt.close(fig)
    print("- Saved: trajectories.png")
    
    fig = behavior_viz.plot_action_distribution(env)
    fig.savefig('action_distribution.png', dpi=150, bbox_inches='tight')
    plt.close(fig)
    print("- Saved: action_distribution.png")
    
    # 2. Cost visualizations
    cost_viz = CostVisualizer()
    
    fig = cost_viz.plot_cost_over_time(cost_tracker, cumulative=True)
    fig.savefig('cost_over_time.png', dpi=150, bbox_inches='tight')
    plt.close(fig)
    print("- Saved: cost_over_time.png")
    
    fig = cost_viz.plot_cost_breakdown(cost_tracker)
    fig.savefig('cost_breakdown.png', dpi=150, bbox_inches='tight')
    plt.close(fig)
    print("- Saved: cost_breakdown.png")
    
    # 3. Full dashboard
    dashboard = PerformanceDashboard()
    dashboard.create_full_dashboard(
        env, cost_tracker, complexity_analyzer,
        'full_dashboard.png'
    )
    print("- Saved: full_dashboard.png")
    
    # 4. Export all formats
    exporter = VisualizationExporter('./visualization_output')
    
    # Re-create figures for export
    fig = behavior_viz.plot_agent_trajectories(env)
    files = exporter.export_figure(fig, 'trajectories', 
                                   ['png', 'pdf', 'svg'])
    plt.close(fig)
    print(f"- Exported {len(files)} trajectory formats")
    
    print("\nVisualization complete!")


if __name__ == "__main__":
    main()
```

### C.5.4 Integration with FAGA

The following example demonstrates integration with the FAGA (Fault-Aware Governance Architecture) described in Chapter 5:

```python
"""
FAGA Integration Example
"""

from agent_simulation_framework import (
    Agent, AgentState, Environment, Message
)
from typing import Optional


class FAGAAgent(Agent):
    """
    Agent implementation with FAGA governance integration.
    
    This agent type incorporates fault-aware governance mechanisms
    including health monitoring, circuit breakers, and recovery
    procedures.
    """
    
    def __init__(self, **kwargs):
        """Initialize FAGA agent."""
        super().__init__(agent_type="faga", **kwargs)
        
        # FAGA-specific state
        self.health_score = 1.0
        self.failure_count = 0
        self.circuit_open = False
        self.recovery_attempts = 0
        
        # Governance parameters
        self.max_failures = self.config.get('max_failures', 3)
        self.recovery_timeout = self.config.get('recovery_timeout', 5)
        
    def perceive(self, environment_state: Dict[str, Any]) -> None:
        """Process perception with health monitoring."""
        # Update beliefs
        for key, value in environment_state.items():
            self.state.update_belief(key, value)
        
        # Check for governance signals
        if 'governance_command' in environment_state:
            self._handle_governance_command(
                environment_state['governance_command']
            )
        
        self.state.add_observation(environment_state)
    
    def decide(self) -> Dict[str, Any]:
        """Generate action with fault awareness."""
        # Check circuit breaker
        if self.circuit_open:
            return {'type': 'wait', 'params': {'reason': 'circuit_open'}}
        
        # Check health
        if self.health_score < 0.5:
            return {'type': 'recover', 'params': {'health': self.health_score}}
        
        # Normal decision making
        return self._normal_decide()
    
    def act(self, action: Dict[str, Any]) -> Dict[str, Any]:
        """Execute action with outcome tracking."""
        try:
            outcome = self._execute_action(action)
            
            # Update health based on success
            if outcome.get('success', False):
                self.health_score = min(1.0, self.health_score + 0.1)
                self.failure_count = max(0, self.failure_count - 1)
            else:
                self._handle_failure()
            
            self._record_action(action, outcome)
            return outcome
            
        except Exception as e:
            self._handle_failure()
            return {
                'success': False,
                'error': str(e),
                'health': self.health_score
            }
    
    def _handle_failure(self) -> None:
        """Process action failure."""
        self.failure_count += 1
        self.health_score = max(0.0, self.health_score - 0.3)
        
        # Open circuit if too many failures
        if self.failure_count >= self.max_failures:
            self.circuit_open = True
            self.status = AgentStatus.SUSPENDED
    
    def _handle_governance_command(self, command: Dict[str, Any]) -> None:
        """Process governance command."""
        cmd_type = command.get('type')
        
        if cmd_type == 'recover':
            self._attempt_recovery()
        elif cmd_type == 'terminate':
            self.status = AgentStatus.TERMINATED
        elif cmd_type == 'reset_circuit':
            self.circuit_open = False
            self.failure_count = 0
            self.status = AgentStatus.ACTIVE
    
    def _attempt_recovery(self) -> None:
        """Attempt agent recovery."""
        self.recovery_attempts += 1
        self.health_score = min(1.0, self.health_score + 0.5)
        
        if self.health_score > 0.7:
            self.circuit_open = False
            self.status = AgentStatus.ACTIVE
    
    def _normal_decide(self) -> Dict[str, Any]:
        """Normal decision logic."""
        goals = self.state.goals
        if goals:
            return {'type': 'work_toward', 'params': {'goal': goals[0]}}
        return {'type': 'explore', 'params': {}}
    
    def _execute_action(self, action: Dict[str, Any]) -> Dict[str, Any]:
        """Execute action and return outcome."""
        # Simulate action execution
        import random
        success = random.random() > 0.1  # 90% success rate
        
        return {
            'success': success,
            'effects': [f"Executed {action['type']}"],
            'timestamp': datetime.now()
        }
    
    def _handle_message(self, message: Message) -> Optional[Dict[str, Any]]:
        """Process incoming message."""
        if message.message_type == 'health_check':
            return {
                'recipient': message.sender_id,
                'type': 'health_status',
                'payload': {
                    'health_score': self.health_score,
                    'status': self.status.value
                }
            }
        return None


def create_faga_simulation():
    """Create simulation with FAGA agents."""
    env = Environment({
        'dimensions': (150, 150),
        'initial_state': {'resources': {}}
    })
    
    # Create FAGA agents with different configurations
    for i in range(5):
        agent = FAGAAgent(
            initial_state=AgentState(
                goals=['maintain_health', 'perform_tasks'],
                resources={'energy': 100}
            ),
            config={
                'max_failures': 3,
                'recovery_timeout': 5
            }
        )
        agent.state.beliefs['position'] = (
            75 + (i - 2) * 20,
            75 + (i % 2) * 20
        )
        env.register_agent(agent)
    
    return env
```

### C.5.5 Complete Working Example

The following complete example demonstrates the full workflow from simulation setup through measurement to visualization:

```python
"""
Complete Working Example: Full Pipeline
"""

import os
from agent_simulation_framework import (
    SimulationConfig, Environment,
    ReactiveAgent, DeliberativeAgent, AgentState,
    MetricsCollector, CostTracker, ComplexityAnalyzer,
    MeasurementReport, MeasurementDecorator,
    BehaviorVisualizer, CostVisualizer, PerformanceDashboard,
    VisualizationExporter
)


def run_complete_pipeline():
    """
    Execute complete simulation pipeline with all components.
    
    Returns:
        Dictionary with results and output paths
    """
    # Setup
    output_dir = './simulation_output'
    os.makedirs(output_dir, exist_ok=True)
    
    print("=" * 60)
    print("AGENT SIMULATION FRAMEWORK - Complete Pipeline")
    print("=" * 60)
    
    # Phase 1: Setup and Configuration
    print("\n[Phase 1] Configuration...")
    config = SimulationConfig({
        'environment': {
            'dimensions': (200, 200),
            'initial_state': {
                'resources': {'food': 100, 'water': 100, 'energy': 100}
            }
        },
        'simulation': {
            'max_steps': 100,
            'random_seed': 42
        }
    })
    print("  - Configuration loaded")
    
    # Phase 2: Environment Creation
    print("\n[Phase 2] Environment Setup...")
    env = Environment(config.config['environment'])
    print(f"  - Environment created: {env.dimensions}")
    
    # Phase 3: Agent Creation
    print("\n[Phase 3] Agent Creation...")
    
    # Create reactive agents
    def seek_resources(perception):
        resources = perception.get('global_state', {}).get('resources', {})
        if resources.get('food', 0) > 10:
            return {'type': 'gather', 'params': {'resource': 'food'}}
        return {'type': 'explore', 'params': {}}
    
    for i in range(3):
        agent = ReactiveAgent(
            rules=[seek_resources],
            config={'effort': 1.0}
        )
        agent.state.beliefs['position'] = (
            50 + i * 50, 50 + i * 30
        )
        env.register_agent(agent)
    
    # Create deliberative agents
    for i in range(2):
        agent = DeliberativeAgent(
            initial_state=AgentState(
                goals=['maximize_resources', 'cooperate'],
                resources={'energy': 100}
            ),
            config={'effort': 1.5}
        )
        agent.state.beliefs['position'] = (
            100 + i * 30, 100 + i * 40
        )
        env.register_agent(agent)
    
    print(f"  - Created {len(env.agents)} agents")
    
    # Phase 4: Measurement Setup
    print("\n[Phase 4] Measurement Setup...")
    collector = MetricsCollector(sampling_interval=1.0)
    cost_tracker = CostTracker()
    complexity_analyzer = ComplexityAnalyzer()
    
    # Instrument agents
    decorator = MeasurementDecorator(collector, 'agent_execution')
    for agent in env.agents.values():
        agent.decide = decorator(agent.decide)
    
    print("  - Measurement infrastructure ready")
    
    # Phase 5: Simulation Execution
    print("\n[Phase 5] Running Simulation...")
    
    for step in range(50):
        # Execute step
        result = env.step()
        
        # Record costs
        cost_tracker.record_agent_cost('agent_step', len(env.agents))
        
        cost_tracker.record_computational_cost({
            'cpu_seconds': 0.01 * len(env.agents),
            'memory_gb_hours': 0.001
        })
        
        # Periodic complexity analysis
        if step % 10 == 0:
            complexity_analyzer.compute_system_complexity(env)
        
        if step % 10 == 0:
            print(f"  - Step {step}: {len(env.agents)} agents active")
    
    print(f"  - Simulation completed: {env.time_step} steps")
    
    # Phase 6: Report Generation
    print("\n[Phase 6] Generating Reports...")
    report_gen = MeasurementReport(cost_tracker, complexity_analyzer)
    report = report_gen.generate(env)
    
    report_gen.export_json(
        os.path.join(output_dir, 'measurement_report.json'),
        env
    )
    report_gen.export_markdown(
        os.path.join(output_dir, 'measurement_report.md'),
        env
    )
    print("  - Reports exported")
    
    # Phase 7: Visualization
    print("\n[Phase 7] Creating Visualizations...")
    
    behavior_viz = BehaviorVisualizer()
    cost_viz = CostVisualizer()
    dashboard = PerformanceDashboard()
    exporter = VisualizationExporter(output_dir)
    
    # Generate and export visualizations
    fig = behavior_viz.plot_agent_trajectories(env)
    exporter.export_figure(fig, 'trajectories', ['png', 'pdf'])
    plt.close(fig)
    
    fig = cost_viz.plot_cost_over_time(cost_tracker)
    exporter.export_figure(fig, 'cost_evolution', ['png', 'pdf'])
    plt.close(fig)
    
    dashboard.create_full_dashboard(
        env, cost_tracker, complexity_analyzer,
        os.path.join(output_dir, 'dashboard.png')
    )
    
    print("  - Visualizations created")
    
    # Summary
    print("\n" + "=" * 60)
    print("SIMULATION SUMMARY")
    print("=" * 60)
    print(f"Total steps: {env.time_step}")
    print(f"Active agents: {len(env.agents)}")
    print(f"Total cost: ${report['cost_analysis']['total_cost']:.6f}")
    print(f"State entropy: {report['complexity_analysis']['state_entropy']:.4f}")
    print(f"\nOutput directory: {output_dir}")
    print("=" * 60)
    
    return {
        'environment': env,
        'report': report,
        'output_dir': output_dir
    }


if __name__ == "__main__":
    results = run_complete_pipeline()
```

---

## References

[1] S. Franklin and A. Graesser, "Is it an agent, or just a program?: A taxonomy for autonomous agents," in *Proc. Int. Workshop on Agent Theories, Architectures, and Languages*, 1996, pp. 21-35.

[2] M. Wooldridge, *An Introduction to MultiAgent Systems*, 2nd ed. Hoboken, NJ: John Wiley & Sons, 2009.

[3] N. R. Jennings, "On agent-based software engineering," *Artificial Intelligence*, vol. 117, no. 2, pp. 277-296, 2000.

[4] R. C. Martin, *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Upper Saddle River, NJ: Prentice Hall, 2017.

[5] Y. Shoham and K. Leyton-Brown, *Multiagent Systems: Algorithmic, Game-Theoretic, and Logical Foundations*. Cambridge, UK: Cambridge University Press, 2009.

[6] C. R. Harris et al., "Array programming with NumPy," *Nature*, vol. 585, no. 7825, pp. 357-362, 2020.

[7] W. McKinney, "Data structures for statistical computing in Python," in *Proc. 9th Python in Science Conference*, 2010, pp. 56-61.

[8] J. D. Hunter, "Matplotlib: A 2D graphics environment," *Computing in Science & Engineering*, vol. 9, no. 3, pp. 90-95, 2007.

[9] A. A. Hagberg, D. A. Schult, and P. J. Swart, "Exploring network structure, dynamics, and function using NetworkX," in *Proc. 7th Python in Science Conference*, 2008, pp. 11-15.

[10] N. Matloff, *Introduction to Discrete-Event Simulation and the SimPy Language*. Davis, CA: University of California, Davis, 2008.

[11] V. R. Basili and D. M. Weiss, "A methodology for collecting valid software engineering data," *IEEE Trans. Software Engineering*, vol. SE-10, no. 6, pp. 728-738, 1984.

[12] T. M. Cover and J. A. Thomas, *Elements of Information Theory*, 2nd ed. Hoboken, NJ: John Wiley & Sons, 2006.

[13] M. E. J. Newman, *Networks: An Introduction*. Oxford, UK: Oxford University Press, 2010.

[14] M. Dorigo and L. M. Gambardella, "Ant colony system: A cooperative learning approach to the traveling salesman problem," *IEEE Trans. Evolutionary Computation*, vol. 1, no. 1, pp. 53-66, 1997.

[15] S. Russell and P. Norvig, *Artificial Intelligence: A Modern Approach*, 4th ed. Hoboken, NJ: Pearson, 2020.

---

*End of Appendix C*
