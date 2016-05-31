

#A 4.2: RING CHART


## Description

Ring charts are an extension of the conventional pie chart. They allow the display of several datasets of the same configuration, or those with data related to each other, within one chart, making the different sets and their characteristics immediately comparable (Behrens, 2008).


## Required Data

Use ring charts to display datasets where the magnitudes of single data items within a set sum up to the set’s total amount. Usually, the
datasets have identical configurations, i.e. they share the same number and type of member elements in this case ring charts are normally used to display data of the same set at different times. Alternatively, the rings can contain sets of different configuration but relate to each other (Behrens, 2008).


## Usage

Draw a set of concentric rings, one ring per dataset. Separate each ring into segments (similar to the pie chart), with each segment representing one proportional value of the respective dataset. For the sake of clarity, give each segment of one ring a distinct color or texture. If several rings display the same dataset configuration, stay consistent with the fill coding scheme for all rings: Use the same color or texture for the same variables throughout the rings (Behrens, 2008).


## Rationale

Ring charts relate to pie charts just like stacked area charts to line diagrams: By incorporating several datasets of identical type and scale into the same representation, it is much easier for the user to make comparisons between these sets than having several pie charts standing next to each other. Another, more pragmatic advantage of this chart method is the space saving aspect: The more sets you  incorporate into one ring chart, the more area you save compared to a set of pie charts (Behrens, 2008).


## Related Patterns

* A 3.3 Dot Matrix
* A 3.4 Stacked Bar Chart
* A 3.5 Isometric Bar Chart
* A 4.1 Simple Pie Chart 

# PYTHON IMPLEMENTATION 


## Data Set


~~~~{.python}
from datos import data
d=data('mtcars')
~~~~~~~~~~~~~




## Dependences

* Matplotlib
* Seaborn
* Pyqtgraph
* Pandas


## Code Example


### Matplotlib


~~~~{.python}
import matplotlib.pyplot as plt
from datos import data
import pandas
import numpy as np

d=data('mtcars')
subset1, subset2, subset3= d[d.cyl==4], d[d.cyl==6], d[d.cyl==8]
ps = pandas.Series([i for i in subset1.gear])
c1 = ps.value_counts()
ps = pandas.Series([i for i in subset2.gear])
c2 = ps.value_counts()
ps = pandas.Series([i for i in subset3.gear])
c3 = ps.value_counts()

def pie(ax, values, **kwargs):
    wedges, _, labels = ax.pie(values, autopct='%1.1f%%', **kwargs)
    return wedges

fig, ax = plt.subplots()
ax.axis('equal')
width = 0.35
kwargs = dict(colors=[ '#FF9999','#66FF66'], startangle=90)
outside = pie(ax, c3.sort_index(), radius=1, pctdistance=1-width/2,
**kwargs)
kwargs = dict(colors=['#FF9999', 'lightskyblue','#66FF66' ],
startangle=90)
inside = pie(ax, c2.sort_index(), radius=1-width, pctdistance=1 -
(width/2) / (1-width), **kwargs)
center = pie(ax, c1.sort_index(), radius=1-2*width, pctdistance=1 -
(width/2) / (1-width), **kwargs)
plt.setp(center+inside + outside, width=width, edgecolor='white')
ax.legend(inside[::-1], ['5 Gear', '4 Gear', '3 Gear'], frameon=False)
kwargs = dict(size=13, color='white', va='center', fontweight='bold')
ax.text(0, 0, '4 Cylindres', ha='center', bbox=dict(boxstyle='round',
facecolor='coral', edgecolor='none'),**kwargs)
ax.annotate('8 Cylindres', (0, 0), xytext=(np.radians(-45), 1),
bbox=dict(boxstyle='round', facecolor='green', edgecolor='none'),
            textcoords='polar', ha='left', **kwargs)
ax.annotate('6 Cylindres', (0, 0), xytext=(np.radians(-20), 0.9),
bbox=dict(boxstyle='round', facecolor='blue', edgecolor='none'),
            textcoords='polar', ha='right', **kwargs)
plt.title("Gear Car's Distribution by Cylindres", size=18)
plt.show()
~~~~~~~~~~~~~

![](figures/A42Ring_ChartPy_figure2_1.png)\



### Seaborn




### Pyqtgraph




### References

R IMPLEMENTATION
================

Data Set
--------

    table(mtcars$cyl)

    ## 
    ##  4  6  8 
    ## 11  7 14

Dependences
-----------

-   lattice
-   ggplot2

Code Example
------------

### Graphics

### Lattice

### ggplot2

    library(ggplot2)
    t<-table(mtcars$cyl, mtcars$gear)
    x<-as.data.frame(t)
    colnames(x)<-c("Cylindres", "Gear","Frequency")
    bp <- ggplot(x, aes(x =Cylindres,y=Frequency, fill = Gear)) +
      geom_bar(width = 0.9,  stat = "identity", position="fill") +labs (title="Gear Car's Distribution by Cylindres")
    pie <-bp+coord_polar("y", start=0)
    pie

![](A42Ring_ChartR_files/figure-markdown_strict/unnamed-chunk-4-1.png)<!-- -->

References
----------
