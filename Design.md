Design goals & philosophy:
- modular task system
- linear workflow
- standardized input/output file mapping, as much as possible
- room for user to implement own methods & techniques inside of tasks
- object oriented system
- linear object class inheritance (no diamond inheritance, multiple inheritance)
- Python 2/3 compatible
- **the main pipeline script (e.g. `pipeline.py`) should be easy to read and follow; sequester complex program logic in external modules (e.g. `base-classes.py`, etc.)**

To Be Avoided: 
- complex branching
- excessively deep inheritance; currently at 2 base levels + 1 user level, try not to go any deeper