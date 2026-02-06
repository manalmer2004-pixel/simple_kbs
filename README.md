# Simple Knowledge-Based System (KBS)

## Overview

This Python program demonstrates a basic Knowledge-Based System, a type of AI system that stores facts and uses logical rules to infer new information.

The system has three main parts:

- **Facts** – Statements known to be true (stored in a set)
- **Rules** – IF–THEN logic that defines how new facts are derived
- **Inference Engine** – Applies rules to existing facts to produce new ones

## Features

The KnowledgeBase class allows users to:

- Add facts (`add_fact`)
- Add rules (`add_rule`)
- Generate new knowledge (`infer`)

The system uses **forward chaining**, meaning it starts with known facts and keeps applying rules to discover new facts.



## How It Works

1. **Add Facts**: Start by adding known facts to the knowledge base
2. **Add Rules**: Define IF-THEN rules that connect facts
3. **Infer**: The inference engine applies rules to generate new facts
4. **Iterate**: The process can be repeated with new facts to chain multiple inferences

This demonstrates the core concept of forward chaining inference in artificial intelligence systems.