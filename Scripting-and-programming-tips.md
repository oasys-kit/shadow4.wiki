This contains some tips to help users writing scripts.

## 1) Calculate output (reflection) angles in a footprint

This simulates the data in the angle.xx files in shadow3

Add a Script widget attached at your element and write:

![image](https://github.com/user-attachments/assets/9608177d-e326-45ba-a3d9-bebacf2c8f35)


```
import numpy

#
# extract input data
#
x = in_object_1.footprint.get_columns([1,2,3])
v = in_object_1.footprint.get_columns([4,5,6])
beamline_elements_list = in_object_1.beamline.get_beamline_elements()
normal = beamline_elements_list[-1].get_optical_element().get_optical_surface_instance().get_normal(x)
normal *= -1.0 # conic surfaces return downwards normal
print(x.shape, v.shape, normal.shape)

#
# calculate angle between normal and output direction
#

# note vector_dot accepts array(npoints,3) and x, v and normal are array(3,npoints).
from shadow4.tools.arrayofvectors import vector_dot
cos_angles = vector_dot(v.T, normal.T)
mrad = 1e3 * (numpy.pi / 2 - numpy.arccos(cos_angles) )

#
# make the plot
#
from srxraylib.plot.gol import plot_scatter
plot_scatter(mrad, in_object_1.footprint.get_column(23), plot_histograms=0, xtitle="Grazing angle [mrad]", ytitle="Intensity" )


```