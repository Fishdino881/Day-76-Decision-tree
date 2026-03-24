# Day-76-Decision-tree

###  Overview

**Decision Tree** is a **supervised machine learning algorithm** used for **classification and regression**.

It works by splitting data into branches based on conditions, forming a **tree-like structure**.

---

##  How Decision Tree Works

* Start with the **root node**
* Split data based on the best feature
* Create **decision nodes** and **leaf nodes**
* Continue splitting until a stopping condition is met

---

##  Key Components

* **Root Node** → Starting point
* **Decision Node** → Condition-based split
* **Leaf Node** → Final output

---

##  Splitting Criteria

* **Gini Impurity**
* **Entropy (Information Gain)**

These help choose the best feature for splitting.

---

##  Implementation (Python)

```python
from sklearn.tree import DecisionTreeClassifier
import numpy as np

X = np.array([[1], [2], [3], [4]])
y = np.array([0, 0, 1, 1])

model = DecisionTreeClassifier()
model.fit(X, y)

prediction = model.predict([[2.5]])
print(prediction)
```

---

##  Advantages

- Easy to understand and visualize
- Works for both classification & regression
- Handles non-linear data

---

##  Disadvantages

* Can overfit easily
* Sensitive to small data changes

---

##  Use Cases

* Fraud detection
* Customer segmentation
* Medical diagnosis
* Decision-making systems

---

##  Key Takeaways

- Tree-based model for decision making
- Uses feature splitting for predictions
- Simple yet powerful algorithm

