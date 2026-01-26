# Photo Grid Optimizer

Hello, welcome to the photo grid optimizer!

I have been casually taking photos on my Pentax Espio for the last couple years, but one thing that really annoys me is having to figure out how to construct a visually appealing layout in a grid gallery.

So I decided to do something about it.

## What It Does

This tool automatically arranges your photos into a visually harmonious grid by analyzing color characteristics and finding optimal layouts where adjacent images complement each other.

## How It Works

Two optimization approaches:

**Evolutionary Algorithm**: Computes HSV color histograms, calculates photo similarity using Bhattacharyya distance, then uses genetic mutations (swaps, reversals, shuffles) to evolve optimal arrangements that maximize contrast between adjacent photos.

**Cluster-Based Serpentine**: Groups photos by color palette using K-means clustering, finds smooth transition points between clusters, then creates a serpentine pattern that flows naturally through the grid.

## Installation

```bash
pip install opencv-python scikit-learn numpy matplotlib
```

## Usage

1. Place photos in a `pictures/` directory
2. Open `PhotoGridOptimizer.ipynb` and run the setup cells
3. Choose an optimization approach:

```python
# Evolutionary (maximizes adjacent contrast)
best_arrangement = evolution(pics, num_gens=2000, num_population=2000, cols=4)

# Cluster-based serpentine (smooth color transitions)
serpentine_arrangement = create_serpentine_gradient(pic_clusters, correlation_mat, cols=4)

# Display result
display_grid(best_arrangement, cols=4)
```

## Configuration

Key parameters: `cols` (grid columns), `num_gens` (evolutionary generations), `num_population` (population size), `max_block_length` (mutation block size)

## Requirements

Python 3.x, OpenCV, scikit-learn, NumPy, Matplotlib

```bash
pip install opencv-python scikit-learn numpy matplotlib
```

## Tips

- Varied color palettes create more interesting arrangements
- Try both approaches—they produce different aesthetics
- Increase generations/population for larger photo collections

Happy organizing! 📸
