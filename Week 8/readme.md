# Week 8 – Scaled Dot-Product Attention and Multi-Head Attention Using PyTorch

## 1. Project Overview

In Week 8, I implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch.

Attention is an important concept in Transformer models. It helps a model understand the relationship between different words or tokens in a sequence.

In this practical, Query (Q), Key (K), and Value (V) matrices are used to calculate attention scores and generate attention outputs. I also implemented Multi-Head Attention to understand how multiple attention heads work together.

## 2. Objectives

- Understand the concept of attention mechanisms.
- Implement Scaled Dot-Product Attention using PyTorch.
- Understand Query, Key, and Value matrices.
- Calculate attention scores.
- Apply scaling and softmax operations.
- Implement causal masking.
- Build Multi-Head Attention using PyTorch.
- Understand how multiple attention heads process input embeddings.

## 3. Technologies Used

- **Python:** Main programming language.
- **PyTorch:** Used for tensor operations and neural network implementation.
- **Math:** Used for scaling attention scores.
- **VS Code:** Development environment.

## 4. Project Structure

```text
Week8/
│
├── main.py
└── requirements.txt
```

**File Description:**

- `main.py` – Contains the implementation of Scaled Dot-Product Attention and Multi-Head Attention.
- `requirements.txt` – Contains the required PyTorch library.

## 5. Concepts Used

### 5.1 Query, Key, and Value

Attention uses three important components:

- **Query (Q):** Represents what information we are looking for.
- **Key (K):** Represents the information available for comparison.
- **Value (V):** Contains the actual information used to generate the output.

### 5.2 Scaled Dot-Product Attention

Scaled Dot-Product Attention calculates the relationship between Query and Key and uses the result to combine Value vectors.

The formula is:

Attention(Q, K, V) = softmax(QKᵀ / √dₖ) V

Where:
- Q = Query matrix
- K = Key matrix
- V = Value matrix
- Kᵀ = Transpose of Key
- dₖ = Dimension of Key vectors
- Softmax = Converts scores into attention weights

### 5.3 Softmax

Softmax converts attention scores into probabilities or weights.

These weights help the model decide how much importance to give to each input position.

### 5.4 Causal Masking

Causal masking prevents a token from looking at future tokens.

It is useful in autoregressive language generation, where the model generates text one token at a time.

### 5.5 Multi-Head Attention

Multi-Head Attention uses multiple attention heads to capture different relationships between tokens.

Each head performs attention separately. Their outputs are combined and passed through a final linear projection.

## 6. Implementation

### Step 1: Create the Project Folder

Create a folder named `week8` in VS Code.

Inside the folder, create:
- `main.py`
- `requirements.txt`

### Step 2: Import Required Libraries

The following libraries are imported in Python:

```python
import torch
import math
import torch.nn as nn
```

- `torch` is used for tensor operations.
- `math` is used for the square root calculation.
- `torch.nn` is used to create neural network layers.

### Step 3: Implement Scaled Dot-Product Attention

Create a function named:

```python
def scaled_dot_product_attention(Q, K, V, causal=False):
```

The function performs the following operations:

1. Calculates Query multiplied by the transpose of Key.
2. Scales the attention scores by dividing them by the square root of the Key dimension.
3. Applies a causal mask if required.
4. Uses softmax to calculate attention weights.
5. Multiplies attention weights with the Value matrix.
6. Returns the attention output and attention weights.

### Step 4: Create Query, Key, and Value

Random tensors are created using PyTorch:

```python
Q = torch.randn(1, 3, 4)
K = torch.randn(1, 3, 4)
V = torch.randn(1, 3, 4)
```

These tensors are used as sample inputs for testing Scaled Dot-Product Attention.

### Step 5: Implement Multi-Head Attention

A class named `MultiHeadAttention` is created using `nn.Module`.

It performs the following operations:

1. Initializes the embedding dimension and number of heads.
2. Creates linear layers for Query, Key, and Value.
3. Splits the input into multiple attention heads.
4. Applies Scaled Dot-Product Attention to each head.
5. Combines the outputs of all attention heads.
6. Applies the final linear projection.
7. Returns the final output and attention weights.

### Step 6: Test Multi-Head Attention

The following values are used:

```python
embed_dim = 8
num_heads = 2

x = torch.randn(1, 3, embed_dim)
```

The program creates a Multi-Head Attention object and processes the input embeddings.

## 7. Working Process

1. Import PyTorch and Math libraries.
2. Define the Scaled Dot-Product Attention function.
3. Calculate attention scores using Query and Key.
4. Scale the scores.
5. Apply causal masking when required.
6. Calculate attention weights using softmax.
7. Generate the attention output using Value.
8. Create the Multi-Head Attention class.
9. Split the input into multiple heads.
10. Combine the attention outputs and generate the final result.

## 8. Installation and Execution

### Install Dependencies

Add the following library to `requirements.txt`:

```text
torch
```

Install the dependency:

```bash
python -m pip install -r requirements.txt
```

### Run the Program

```bash
python main.py
```

## 9. Expected Output

The program displays two sections:

**Scaled Dot-Product Attention**
- Query Shape
- Key Shape
- Value Shape
- Attention Weights
- Attention Output
- Output Shape

**Multi-Head Attention**
- Input Shape
- Number of Heads
- Attention Weights Shape
- Multi-Head Attention Output
- Output Shape

The exact tensor values may differ because random tensors and neural network weights are initialized during execution.

## 10. Learning Outcomes

Through this practical, I learned:

- How attention mechanisms work in Transformer models.
- How Query, Key, and Value are used in attention.
- How to calculate scaled attention scores.
- How softmax generates attention weights.
- How causal masking prevents access to future tokens.
- How Multi-Head Attention works.
- How to use PyTorch for implementing attention mechanisms.
- How multiple attention heads are combined to generate the final output.

## 11. Future Improvements

- Experiment with different numbers of attention heads.
- Test with different embedding dimensions.
- Implement attention using real text embeddings.
- Explore different causal masking configurations.
- Integrate the attention mechanism into a simple Transformer model.

## 12. Conclusion

In Week 8, I implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. I learned how Query, Key, and Value are used to calculate attention scores and how multiple attention heads capture different relationships between tokens. This practical helped me understand the working of attention mechanisms, which are an important part of Transformer-based Generative AI models.
