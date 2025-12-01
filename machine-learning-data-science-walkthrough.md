# Machine Learning & Data Science Walkthrough

## TensorFlow
### Basic Neural Network
```python
import tensorflow as tf
from tensorflow import keras
import numpy as np

# Load dataset
(x_train, y_train), (x_test, y_test) = keras.datasets.mnist.load_data()

# Normalize data
x_train = x_train / 255.0
x_test = x_test / 255.0

# Build model
model = keras.Sequential([
    keras.layers.Flatten(input_shape=(28, 28)),
    keras.layers.Dense(128, activation='relu'),
    keras.layers.Dropout(0.2),
    keras.layers.Dense(10, activation='softmax')
])

# Compile
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

# Train
model.fit(x_train, y_train, epochs=5, validation_split=0.2)

# Evaluate
test_loss, test_acc = model.evaluate(x_test, y_test)
print(f'Test accuracy: {test_acc}')

# Predict
predictions = model.predict(x_test[:5])
```

**Install:** `pip install tensorflow`

### Use Cases
- Deep learning, neural networks, computer vision, NLP

---

## PyTorch
### Basic Neural Network
```python
import torch
import torch.nn as nn
import torch.optim as optim
from torchvision import datasets, transforms

# Define model
class Net(nn.Module):
    def __init__(self):
        super(Net, self).__init__()
        self.fc1 = nn.Linear(28 * 28, 128)
        self.fc2 = nn.Linear(128, 10)
        self.dropout = nn.Dropout(0.2)
    
    def forward(self, x):
        x = x.view(-1, 28 * 28)
        x = torch.relu(self.fc1(x))
        x = self.dropout(x)
        x = self.fc2(x)
        return x

# Load data
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])

train_dataset = datasets.MNIST('./data', train=True, download=True, transform=transform)
train_loader = torch.utils.data.DataLoader(train_dataset, batch_size=64, shuffle=True)

# Initialize model, loss, optimizer
model = Net()
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Train
for epoch in range(5):
    for batch_idx, (data, target) in enumerate(train_loader):
        optimizer.zero_grad()
        output = model(data)
        loss = criterion(output, target)
        loss.backward()
        optimizer.step()
    print(f'Epoch {epoch+1}, Loss: {loss.item():.4f}')
```

**Install:** `pip install torch torchvision`

### Use Cases
- Research-focused deep learning, dynamic computation graphs

---

## scikit-learn
### Classification Example
```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report

# Load data
iris = load_iris()
X, y = iris.data, iris.target

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train model
clf = RandomForestClassifier(n_estimators=100, random_state=42)
clf.fit(X_train, y_train)

# Predict
y_pred = clf.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f'Accuracy: {accuracy:.2f}')
print(classification_report(y_test, y_pred, target_names=iris.target_names))
```

**Install:** `pip install scikit-learn`

### Use Cases
- Classical ML algorithms, preprocessing, model evaluation

---

## Pandas
### Data Analysis
```python
import pandas as pd

# Create DataFrame
data = {
    'name': ['Alice', 'Bob', 'Charlie', 'David'],
    'age': [25, 30, 35, 40],
    'salary': [50000, 60000, 70000, 80000]
}
df = pd.DataFrame(data)

# Read from CSV
df = pd.read_csv('data.csv')

# Basic operations
print(df.head())
print(df.describe())
print(df.info())

# Filter data
high_earners = df[df['salary'] > 60000]

# Group by
avg_salary_by_age = df.groupby('age')['salary'].mean()

# Add column
df['salary_in_k'] = df['salary'] / 1000

# Handle missing data
df.fillna(0, inplace=True)
df.dropna(inplace=True)

# Save to CSV
df.to_csv('output.csv', index=False)
```

**Install:** `pip install pandas`

### Use Cases
- Data manipulation, analysis, cleaning, time series

---

## NumPy
### Numerical Computing
```python
import numpy as np

# Create arrays
arr = np.array([1, 2, 3, 4, 5])
matrix = np.array([[1, 2], [3, 4], [5, 6]])

# Array operations
print(arr * 2)
print(arr + 10)
print(np.sqrt(arr))

# Matrix operations
print(matrix.T)  # Transpose
print(matrix.shape)
print(matrix.reshape(2, 3))

# Statistical operations
print(np.mean(arr))
print(np.std(arr))
print(np.sum(matrix, axis=0))

# Random numbers
random_arr = np.random.rand(3, 3)
normal_dist = np.random.randn(100)

# Linear algebra
a = np.array([[1, 2], [3, 4]])
b = np.array([[5, 6], [7, 8]])
print(np.dot(a, b))  # Matrix multiplication
```

**Install:** `pip install numpy`

### Use Cases
- Numerical computing, arrays, linear algebra, scientific computing

---

## SciPy
### Scientific Computing
```python
from scipy import stats, optimize, integrate
import numpy as np

# Statistics
data = np.random.randn(100)
mean, std = stats.norm.fit(data)
print(f'Mean: {mean}, Std: {std}')

# Hypothesis testing
t_stat, p_value = stats.ttest_1samp(data, 0)
print(f'T-statistic: {t_stat}, P-value: {p_value}')

# Optimization
def f(x):
    return x**2 + 10*np.sin(x)

result = optimize.minimize(f, x0=0)
print(f'Minimum at: {result.x}')

# Integration
result, error = integrate.quad(lambda x: x**2, 0, 1)
print(f'Integral: {result}')
```

**Install:** `pip install scipy`

### Use Cases
- Scientific computing, optimization, signal processing, integration

---

## Matplotlib
### Data Visualization
```python
import matplotlib.pyplot as plt
import numpy as np

# Line plot
x = np.linspace(0, 10, 100)
y = np.sin(x)
plt.plot(x, y, label='sin(x)')
plt.plot(x, np.cos(x), label='cos(x)')
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Trigonometric Functions')
plt.legend()
plt.grid(True)
plt.show()

# Scatter plot
x = np.random.randn(100)
y = np.random.randn(100)
plt.scatter(x, y, alpha=0.5)
plt.title('Scatter Plot')
plt.show()

# Histogram
data = np.random.randn(1000)
plt.hist(data, bins=30, edgecolor='black')
plt.title('Histogram')
plt.show()

# Subplots
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(10, 4))
ax1.plot(x, y)
ax1.set_title('Plot 1')
ax2.scatter(x, y)
ax2.set_title('Plot 2')
plt.tight_layout()
plt.show()
```

**Install:** `pip install matplotlib`

### Use Cases
- Static plots, charts, graphs, publication-quality figures

---

## Plotly
### Interactive Visualizations
```python
import plotly.graph_objects as go
import plotly.express as px
import numpy as np

# Line plot
x = np.linspace(0, 10, 100)
fig = go.Figure()
fig.add_trace(go.Scatter(x=x, y=np.sin(x), name='sin(x)'))
fig.add_trace(go.Scatter(x=x, y=np.cos(x), name='cos(x)'))
fig.update_layout(title='Interactive Plot', xaxis_title='X', yaxis_title='Y')
fig.show()

# With Plotly Express
df = px.data.iris()
fig = px.scatter(df, x='sepal_width', y='sepal_length', color='species')
fig.show()

# 3D Plot
fig = go.Figure(data=[go.Scatter3d(
    x=np.random.randn(100),
    y=np.random.randn(100),
    z=np.random.randn(100),
    mode='markers'
)])
fig.update_layout(title='3D Scatter')
fig.show()

# Dashboard
fig = go.Figure(data=[go.Bar(x=['A', 'B', 'C'], y=[10, 20, 30])])
fig.update_layout(title='Bar Chart')
fig.write_html('dashboard.html')
```

**Install:** `pip install plotly`

### Use Cases
- Interactive plots, dashboards, 3D visualizations, web-based charts
