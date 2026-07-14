# Assignment 1 — Microservice Billing Ledger

A cloud billing service calculates infrastructure costs based on instance runtime and performance tier pricing.

The runtime is:

```python
523450
```

seconds.

The cost per second is:

```python
0.0000153
```

dollars.

Your program should:

1. Calculate the raw billing cost.
2. Display the raw cost formatted to exactly 4 decimal places.
3. Use the math module to calculate the ceiling value of the cost.
4. Use the math module to calculate the floor value of the cost.
5. Display all three values clearly.

---

## Requirements

* Use:

  * `math.ceil()`
  * `math.floor()`
  * String formatting
  * Variables
  * Arithmetic operations

---

## Sample Output

```text
Raw Cost: 8.0088
Ceiling Price: 9
Floor Price: 8
```

---

## Assessment Criteria

* Correct cost calculation
* Proper use of `math.ceil()`
* Proper use of `math.floor()`
* Correct formatting to 4 decimal places
* Clean output formatting

---

## How to Run

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd project-folder
```

3. Run the script:

```bash
python microservice_billing_ledger.py
```

---
