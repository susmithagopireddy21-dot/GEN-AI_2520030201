# Week 8 – Scaled Dot-Product Attention and Multi-Head Attention

## Aim
To implement Scaled Dot-Product Attention and Multi-Head Attention using PyTorch.

## Objectives
- Understand the working of Scaled Dot-Product Attention.
- Calculate attention scores using Query, Key and Value matrices.
- Apply the Softmax function to obtain attention weights.
- Implement Multi-Head Attention using PyTorch.
- Understand the output shapes of attention operations.

## Technologies Used
- Python
- PyTorch
- NumPy

## Files
- `main.py` – Contains the implementation of Scaled Dot-Product Attention and Multi-Head Attention.
- `requirements.txt` – Contains the required Python packages.

## Implementation

### 1. Scaled Dot-Product Attention
The attention mechanism uses Query (Q), Key (K) and Value (V) matrices.

The attention scores are calculated using:

Attention(Q, K, V) = softmax(QKᵀ / √dₖ)V

The implementation calculates attention weights using Softmax and multiplies them with the Value matrix to generate the attention output.

### 2. Multi-Head Attention
Multi-Head Attention divides the input into multiple attention heads. Each head performs attention calculations independently. The results are combined and passed through an output projection layer.

## Execution

Run the following command:

```bash
python main.py
```

## Output

The program executed successfully.

**Scaled Dot-Product Attention:**
- Query Shape: `[1, 3, 4]`
- Key Shape: `[1, 3, 4]`
- Value Shape: `[1, 3, 4]`
- Output Shape: `[1, 3, 4]`

**Multi-Head Attention:**
- Input Shape: `[1, 3, 8]`
- Number of Heads: `2`
- Attention Weights Shape: `[1, 2, 3, 3]`
- Output Shape: `[1, 3, 8]`

## Result
Scaled Dot-Product Attention and Multi-Head Attention were successfully implemented and executed using PyTorch.