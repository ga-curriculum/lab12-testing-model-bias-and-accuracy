# Testing Model Bias and Accuracy

## Learning Objectives

By the end of this lab, students will be able to:

* Evaluate model accuracy using benchmark datasets
* Calculate performance metrics (accuracy, precision, recall)
* Detect potential bias in model predictions
* Compare model performance across demographic subgroups
* Visualize and interpret evaluation results

---

## Lab Scenario

You’ve built a browser-based AI classifier using TensorFlow.js.
Now you need to:

1. Measure its accuracy.
2. Test for bias across demographic groups.
3. Interpret the results and recommend improvements.

You will evaluate a pre-trained classification model using benchmark test data that includes demographic attributes (e.g., gender or age group).

---

# 🏗 Part 1 – Project Setup

### Step 1: Create Project Folder

```
bias-testing-lab/
│── index.html
│── script.js
```

### Step 2: Add TensorFlow.js

Inside `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Model Bias & Accuracy Testing</title>
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest"></script>
</head>
<body>
  <h1>Model Bias and Accuracy Evaluation</h1>
  <div id="results"></div>
  <script src="script.js"></script>
</body>
</html>
```

---

# Part 2 – Load Benchmark Data

In `script.js`, define a small benchmark dataset:

```javascript
const testData = [
  { input: [25, 50000], label: 1, gender: "male" },
  { input: [45, 80000], label: 0, gender: "female" },
  { input: [30, 60000], label: 1, gender: "female" },
  { input: [50, 90000], label: 0, gender: "male" },
  { input: [28, 52000], label: 1, gender: "female" },
  { input: [60, 100000], label: 0, gender: "male" }
];
```

### Dataset Description

* `input` → Features (age, income)
* `label` → Ground truth (1 = approved, 0 = denied)
* `gender` → Demographic variable for bias testing

---

# Part 3 – Load or Define a Model

For this lab, use a simple mock prediction function (simulating a trained model):

```javascript
function mockModelPredict(input) {
  const [age, income] = input;

  if (income > 55000 && age < 50) {
    return 1;
  }
  return 0;
}
```

(You may optionally replace this with a real TensorFlow.js model if available.)

---

# Part 4 – Calculate Accuracy

Add evaluation logic:

```javascript
let correct = 0;

testData.forEach(item => {
  const prediction = mockModelPredict(item.input);
  if (prediction === item.label) {
    correct++;
  }
});

const accuracy = correct / testData.length;
document.getElementById("results").innerHTML += 
  `<p><strong>Accuracy:</strong> ${accuracy}</p>`;
```

### Discussion

* What does accuracy tell us?
* Is accuracy alone enough?

---

# Part 5 – Test for Bias

Now evaluate performance per gender group.

```javascript
function evaluateByGroup(groupName) {
  const groupData = testData.filter(d => d.gender === groupName);
  let correct = 0;

  groupData.forEach(item => {
    const prediction = mockModelPredict(item.input);
    if (prediction === item.label) {
      correct++;
    }
  });

  return correct / groupData.length;
}

const maleAccuracy = evaluateByGroup("male");
const femaleAccuracy = evaluateByGroup("female");

document.getElementById("results").innerHTML += `
  <p><strong>Male Accuracy:</strong> ${maleAccuracy}</p>
  <p><strong>Female Accuracy:</strong> ${femaleAccuracy}</p>
`;
```

---

# Part 6 – Analyze Results

### Questions for Students:

1. Are the accuracies similar across groups?
2. If not, what might cause this difference?
3. Does higher accuracy for one group indicate bias?
4. How could you improve fairness?

---

# Deliverables

Students must submit:

1. Working HTML/JS project
2. Screenshot of:

   * Overall accuracy
   * Accuracy by gender
   * Precision and recall
3. Short reflection (5–7 sentences):

   * Did you observe bias?
   * What metric best captured fairness?
   * What improvements would you recommend?

---

# Expected Learning Outcome

Students will understand that:

* Accuracy ≠ fairness
* Models must be evaluated across subgroups
* Benchmark datasets are essential for ethical AI
* Bias detection is part of responsible AI development
