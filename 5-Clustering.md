### Mini Batch k-means parameters
```
Minimum number of considered k: 2
Maximum number of considered k: 10
Batch Size: 128
Maximum Number of Iterations: 2000 
Number of Initializations: 500
```

The algorithm we employed for detecting the elbow:

```python
import numpy as np

def auto_elbow(n_clusters, inertias):
    '''
    Args:
    n_clusters: list of integers, number of centroids explored
    inertias: list of floats, inertia associated to each centroid

    Returns:
    optimal_k: integer, number of centroids correspondednt to the elbow
    '''
    y = (inertias[0], inertias[-1])
    x = (n_clusters[0], n_clusters[-1])

    alpha, beta = np.polyfit(
        x,
        y,
        1
    )
    grad_line = [beta+alpha*k for k in n_clusters]
    optimal_k = np.argmax([l - i for l, i in zip(grad_line, inertias)])
    optimal_k = optimal_k + 1
    return optimal_k
```

### HMS
**Targets Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/hms/emb_hms.png)

**Clusters Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/hms/emb_cluster_hms.png)

**Clusters Traces Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/hms/combined_plot_hms.png)

### HMG
**Targets Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/hmg/emb_hmg.png)

**Clusters Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/hmg/emb_cluster_hmg.png)

**Clusters Traces Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/hmg/combined_plot_hmg.png)

### JC3
**Targets Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/jc3/emb_jc3.png)

**Clusters Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/jc3/emb_cluster_jc3.png)

**Clusters Traces Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/jc3/combined_plot_jc3.png)

### JC4
**Targets Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/jc4/emb_jc4.png)

**Clusters Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/jc4/emb_cluster_jc4.png)

**Clusters Traces Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/jc4/combined_plot_jc4.png)

### LIS
**Targets Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/lis/emb_lis.png)

**Clusters Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/lis/emb_cluster_lis.png)

**Clusters Traces Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/lis/combined_plot_lis.png)

### LISBF 
**Targets Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/lisbf/emb_lisbf.png)

**Clusters Embedding Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/lisbf/emb_cluster_lisbf.png)

**Clusters Traces Visualization**
![](https://github.com/vb690/modelling_engagement_ammount/blob/master/wiki_images/clusters/lisbf/combined_plot_lisbf.png)