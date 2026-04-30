# Multi-Agent Collaborative Automation System
# Simplified but functional framework using asyncio

import asyncio
from typing import Dict, Any, List
import random

# ---------------- Base Agent ----------------
class BaseAgent:
    def __init__(self, name: str):
        self.name = name

    async def run(self, task: Dict[str, Any]) -> Dict[str, Any]:
        raise NotImplementedError

# ---------------- Concrete Agents ----------------
class DataAgent(BaseAgent):
    async def run(self, task):
        await asyncio.sleep(1)
        data = {"data": random.sample(range(100), 5)}
        print(f"[{self.name}] Generated data: {data}")
        return data

class AnalysisAgent(BaseAgent):
    async def run(self, task):
        await asyncio.sleep(1)
        numbers = task.get("data", [])
        result = {
            "mean": sum(numbers)/len(numbers) if numbers else 0
        }
        print(f"[{self.name}] Analysis result: {result}")
        return result

class DecisionAgent(BaseAgent):
    async def run(self, task):
        await asyncio.sleep(1)
        mean = task.get("mean", 0)
        decision = "HIGH" if mean > 50 else "LOW"
        result = {"decision": decision}
        print(f"[{self.name}] Decision: {result}")
        return result

class ExecutionAgent(BaseAgent):
    async def run(self, task):
        await asyncio.sleep(1)
        decision = task.get("decision")
        result = {"status": f"Executed action for {decision}"}
        print(f"[{self.name}] Execution: {result}")
        return result

# ---------------- Orchestrator ----------------
class Orchestrator:
    def __init__(self):
        self.agents: List[BaseAgent] = []

    def register(self, agent: BaseAgent):
        self.agents.append(agent)

    async def execute(self, initial_task: Dict[str, Any]):
        context = initial_task
        for agent in self.agents:
            result = await agent.run(context)
            context.update(result)
        return context

# ---------------- Advanced: Parallel Execution ----------------
class ParallelOrchestrator:
    def __init__(self, agents: List[BaseAgent]):
        self.agents = agents

    async def execute(self, task: Dict[str, Any]):
        results = await asyncio.gather(*[
            agent.run(task) for agent in self.agents
        ])
        merged = {}
        for r in results:
            merged.update(r)
        return merged

# ---------------- Example Workflow ----------------
async def main():
    orchestrator = Orchestrator()

    orchestrator.register(DataAgent("DataAgent"))
    orchestrator.register(AnalysisAgent("AnalysisAgent"))
    orchestrator.register(DecisionAgent("DecisionAgent"))
    orchestrator.register(ExecutionAgent("ExecutionAgent"))

    result = await orchestrator.execute({})
    print("\nFinal Result:", result)

    # Parallel example
    print("\n--- Parallel Example ---")
    parallel = ParallelOrchestrator([
        DataAgent("P-Data1"),
        DataAgent("P-Data2")
    ])
    parallel_result = await parallel.execute({})
    print("Parallel Result:", parallel_result)

# ---------------- Entry ----------------
if __name__ == "__main__":
    asyncio.run(main())
