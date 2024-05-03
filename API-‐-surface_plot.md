# surface_plot
> xor.surface_plot(model, fname=None, title='The output surface of XOR model', cmap='RdBu', alpha=0.9)
> 

### parameters
- model (nn.Module like) - fitted torch.nn.Module for XOR dataset

### Keyword Arguments
- fname (str, optional) - the filename to save the plotted image. if not None, save image file with fname
- title (str) - the title for plot. Default: The output surface of XOR model
- cmap (str) - color map for surface. Default: RdBu 
- alpha (scalar or None) - used for blending. alpha must be within the 0-1 range, inclusive. 