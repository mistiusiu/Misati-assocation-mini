# Data Mining Association Rules

## Abstract

The project uses WSL Ubuntu 24.04 OS with default configurations as the operating system environment.

## Data Source

Data is randomly generated using a custom function. From a set of 8 items converted to a sorted list, 15 items are selected with a seed of `123`. The seed makes the output a lot more deterministic ensuring that with every iteration run the same 'random' transactions are created.

## Tools and Frameworks

A Jupyter Notebook is employed. Python 3.12 within a virtual environment is run as the kernel for the Jupyter Notebook instance. The modules employed are detailed in the `requirements.txt` file.

## How to Run

1. Create the virtual environment and activate it.

```bash
python3 -m venv .venv
source .venv/bin/activate
which python 
```

2. Download the needed modules.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook and select the virtual environment's Python version as the kernel from which the Jupyter Notebook will base its instance.

4. Run all the code blocks. This will offer output with which to understand the explanations offered.

## Association Rules

### Rules Chosen

The rules I chose are:

- Support
- Confidence
- Lift

The support is `~ 33.33%`. The confidence is `~ 71.43%`. The lift is `~ 1.19`. These values are for salt and olive oil with salt as the antecedent and olive oil as the consequent.

```
  antecedents  consequents   support  confidence      lift
0      (Salt)  (Olive Oil)  0.333333    0.714286  1.190476
```

### Real Life Relation

For the real life relation I will explore the **lift**. Since, `1.19 > 1` this means that there is a postive relation between salt and olive oil. When an individual buys salt they increase their probability of buying olive oil by `~ 19%`. This means that salt is positively influencing the sale of olive oil.

As a result, salt is a useful product for recommendation or bundling.


