# AI Co-worker Engine Prototype

This is a lightweight prototype / pseudocode implementation for the Edtronaut AI Engineer Intern take-home assignment.

The goal is to demonstrate how an AI Co-worker / NPC Agent can be initialized with a persona, retrieve simulation context, manage conversation state, run supervisor checks, and return a structured response.

## Focused Co-worker

For this prototype, I focus on the **Gucci Group CHRO** co-worker from the Gucci Leadership Development simulation.

The CHRO helps the simulation taker design a group-wide leadership system while balancing:

- Group leadership DNA
- Brand autonomy
- Talent development
- Inter-brand mobility
- Competency framework: Vision, Entrepreneurship, Passion, Trust

## Core Ideas

The prototype demonstrates:

1. Persona-based AI character design
2. Memory and simulation state management
3. RAG-style context retrieval
4. Supervisor / Director layer
5. Safety and off-topic checks
6. Structured response format

## Main Function

The main function takes:

```python
persona_id
user_message
user_id
simulation_id
```
