# surface_plot
> ### **xor.surface_plot(model, fname=None, title='The output surface of XOR model', cmap='RdBu', alpha=0.9)**
> 

### parameters
- model (nn.Module like) - fitted torch.nn.Module for XOR dataset

### Keyword Arguments
- fname (str, optional) - the filename to save the plotted image. if not None, save image file with fname
- title (str) - the title for plot. Default: The output surface of XOR model
- cmap (str) - color map for surface. Default: RdBu 
- alpha (scalar or None) - used for blending. alpha must be within the 0-1 range, inclusive. 

### Example
```python
# xor_model: nn.Module fitted by XOR dataset
surface_plot(xor_model, fname='xor_output.png', title='The output surface for XOR', cmap='coolwarm', alpha=0.8)
```
![xor_output](https://github.com/jhlee-colab/xor-visualization/assets/158408101/a55bb301-6513-4503-bbd6-7034e811e42d)
