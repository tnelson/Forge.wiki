Forge is a lightweight modeling language, similar to [Alloy](https://alloytools.org), that has been designed for *teaching* modeling and lightweight formal methods. It comprises three sublanguages or modes:
- Froglet (`#lang forge/bsl`), a core language for modeling using object-oriented intuitions;
- Forge (`#lang forge`), an extension of Frglet to include relations and relational operators;
- Temporal Forge, an extension of Forge to include linear-temporal operators (akin to Alloy 6 or [Electrum](https://github.com/haslab/Electrum)).

Students progress through this language hierarchy as new concepts are introduced in class; this lets the course avoid a steep language-learning curve andcover important practical material earlier than would otherwise be possible.

## Table of Contents
 - [[Installing Forge|Installation]]
 - [[Types and Fields|Sigs]]
 - [[Constraints|Constraints]]
   - [[Logical Operators|Constraints#Logical operators]]   
   - [[Relational Operators|Constraints#relational-operators]]
   - Defining [[Predicates|Constraints#Predicates]] and [[Functions|Constraints#Functions]]
   - [[Quantifiers|Constraints#quantifiers]]
   - [[Temporal Operators (Electrum Mode)|Electrum]]
 - Built-ins: Constants, Relations, and Helpers
   - [[Constants|Constants]]
   - [[Sequences and Reachability|ForgeHelpers]]
   - [[Integers|Integers]]   
 - Running 
   - [[Running Your Model|Running]]
   - [[Visualizing Instances (including custom scripts)|Sterling Visualizer]]
   - [[Testing Your Model (Tests and Examples)|Testing]]
   - [[Forge Options|Options]]
   - [[Details on Bounds|Bounds]] (and [[Instance Bounds|Concrete Instance Bounds]])      
