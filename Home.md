# Amoebas Filters

<p align="justify">The Morphological Amoeba is an image filter class in which the structural elements are adapted to the images with maximum flexibility structures. The morphological filters, whose grains are adapted to the image content in order to maintain homogeneity within each structural element where the amoeba does not cross the boundary and preserve even the small channels.</p>

***

### Mean Filter

This filter is used to reduce the image resolution. It softens the image, often used in image analysis. The filter average gives a picture more "aesthetically pleasing".

This filter is represented by `public static GrayScaleImage amoebaMean(GrayScaleImage img,AdjacencyRelationByAmoebas adj, int threshold);` method.

For example: Using the mean filter in a noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.images.Image2D;
import mmlib4j.images.impl.ImageFactory;
import mmlib4j.utils.AdjacencyRelationByAmoebas;
import mmlib4j.utils.ImageBuilder;

public class AmoebaFilters {		
		public static GrayScaleImage amoebaMean(GrayScaleImage img,AdjacencyRelationByAmoebas adj, int threshold) { 			
			GrayScaleImage imgMeanAmoeba = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
			for(int pixelP=0; pixelP < img.getSize(); pixelP++){
				int count = 0;
				int sum = 0; 
				for(int pixelQ: adj.getAdjacencyPixels(img, threshold, pixelP)){
					sum += img.getPixel(pixelQ);
					count++;
				}
				imgMeanAmoeba.setPixel(pixelP, sum / count);
			}
			return imgMeanAmoeba;
		}
}
```

Results:

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/W68L1AL.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align="center">The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of mean filter with radio 1.5 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/uvb6t2M.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image.</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of mean filter with radio 1.5 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/KesiSKu.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of mean filter with radio 3 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/EHFxlws.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of mean filter with radio 3 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/MZpdNR4.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of mean filter with radio 6 in adjacency circular and 100 threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/2iMTvCg.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of mean filter with radio 6 in adjacency circular and threshold 300</p></td>
</tr>
</table>

***

### Median Filter

The median filter is normally used to reduce noise in an image, somewhat like the mean filter.
For the filters using amoebas, the median ﬁlter preserves well the contour and useful detail in the image.

This filter is represented by `public static GrayScaleImage amoebaMedian(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold);` method.

For example: Using the median filter in noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.images.Image2D;
import mmlib4j.images.impl.ImageFactory;
import mmlib4j.utils.AdjacencyRelationByAmoebas;
import mmlib4j.utils.ImageBuilder;


public class AmoebaFilters {	
     public static GrayScaleImage amoebaMedian(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold){
      GrayScaleImage imgMedianAmoeba = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
			List<Integer> arrayPixels;
			for(int pixelP=0; pixelP < img.getSize(); pixelP++){
				arrayPixels = new ArrayList();
				for(int pixelQ: adj.getAdjacencyPixels(img, threshold, pixelP)){
					arrayPixels.add(img.getPixel(pixelQ));
				}
				Collections.sort(arrayPixels);
				int tamanho = arrayPixels.size();
				int MedianIndex =(tamanho%2==0) ? (tamanho)/2 : (tamanho-1)/2;
				imgMedianAmoeba.setPixel(pixelP,arrayPixels.get(MedianIndex));
			}
			return imgMedianAmoeba;
		}
}
```
Results:

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/630M60r.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of median filter with radio 1.5 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/2tPYLFj.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of median filter with radio 1.5 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/2SM7GR5.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of median filter with radio 3 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/7PgC7ca.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of median filter with radio 3 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/Vl3aISy.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of median filter with radio 6 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/OzbheCM.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of median filter with radio 6 in adjacency circular and threshold 300</p></td>
</tr>
</table>

***

### Maximum Filter

The maximum filter has the function of increasing the bright regions and dark regions diminish.<br>Also used to take the edges of images.

This filter is represented by `public static GrayScaleImage amoebaMaximun(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold);` method.

For example: Using the maximum filter in a noisy image.


```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.images.Image2D;
import mmlib4j.images.impl.ImageFactory;
import mmlib4j.utils.AdjacencyRelationByAmoebas;
import mmlib4j.utils.ImageBuilder;

public class AmoebaFilters {		
		public static GrayScaleImage amoebaMaximun(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold){
			GrayScaleImage imgMaximumAmoeba = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
			List<Integer> arrayPixels;
			for(int pixelP=0; pixelP < img.getSize(); pixelP++){
				arrayPixels = new ArrayList();
				for(int pixelQ: adj.getAdjacencyPixels(img, threshold, pixelP)){
					arrayPixels.add(img.getPixel(pixelQ));
				}
				Collections.sort(arrayPixels);
				imgMaximumAmoeba.setPixel(pixelP,arrayPixels.get(arrayPixels.size()-1));
			}
			return imgMaximumAmoeba;
		}
	}

```
Results:

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/sjOYp6v.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of maximum filter with radio 1.5 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/YNH1WJo.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of maximum filter with radio 1.5 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/YNH1WJo.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of maximum filter with radio 3 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/Yik4Apt.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of maximum filter with radio 3 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/04D8YPC.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of maximum filter with radio 6 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/HP6LZBZ.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of maximum filter with radio 6 in adjacency circular and threshold 300</p></td>
</tr>
</table>

***

### Minimum Filter

The Minimum filter has the function of enhancing the dark regions and light regions decrease.<br>Also used to take the edges of image.

This filter is represented by `public static GrayScaleImage amoebaMinimum(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold);` method.

For example: Using the minimum filter in a noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.images.Image2D;
import mmlib4j.images.impl.ImageFactory;
import mmlib4j.utils.AdjacencyRelationByAmoebas;
import mmlib4j.utils.ImageBuilder;

public class AmoebaFilters {		
		public static GrayScaleImage amoebaMinimum(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold){
			GrayScaleImage imgMinimunAmoeba = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
			List<Integer> arrayPixels;
			for(int pixelP=0;pixelP<img.getSize();pixelP++){
				arrayPixels = new ArrayList();
				for(int pixelQ: adj.getAdjacencyPixels(img, threshold, pixelP)){
					arrayPixels.add(img.getPixel(pixelQ));
				}
				Collections.sort(arrayPixels);
				imgMinimunAmoeba.setPixel(pixelP, arrayPixels.get(0));
			}
			return imgMinimunAmoeba;
		}
}
```

Results:

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/E5vF0xF.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of minimum filter with radio 1.5 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/IaNNLK6.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of minimum filter with radio 1.5 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/6biHi2S.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of minimum filter with radio 3 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/3lL8wFd.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of minimum filter with radio 3 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/vRdQej3.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of minimum filter with radio 6 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/OVVsXRD.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of minimum filter with radio 6 in adjacency circular and threshold 300</p></td>
</tr>
</table>

***

### High-Pass Filter

The highpass filter removes large particles according to their widths as specified by a parameter called filter size. For a given filter size N, the highpass filter eliminates particles with widths greater than or equal to N pixels. Operators capture edges and noise with equal emphasis, leads to suppression of noise along with blurring of edges.

This filter is represented by `public static GrayScaleImage amoebaHighPass(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold, Double timeInterval, Double timeConstant);` method.

For example: Using the highpass filter in a noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.images.Image2D;
import mmlib4j.images.impl.ImageFactory;
import mmlib4j.utils.AdjacencyRelationByAmoebas;
import mmlib4j.utils.ImageBuilder;

public class AmoebaFilters {		
		public static GrayScaleImage amoebaHighPass(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold, 
				Double timeInterval, Double timeConstant){
					GrayScaleImage imgIntermediary = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
					GrayScaleImage imgHighPassAmoeba = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
					Double pixelHigh = timeConstant/(timeConstant+timeInterval);
					for(int pixelP=0; pixelP < img.getSize(); pixelP++){ 
						for(int pixelQ: adj.getAdjacencyPixels(img, threshold, pixelP)){
							imgHighPassAmoeba.setPixel(pixelP,pixelHigh.intValue()*imgIntermediary.getPixel(pixelQ-1)+pixelHigh.intValue()*(img.getPixel(pixelQ)-img.getPixel(pixelQ-1)));
						}
					}
					return imgHighPassAmoeba;
		}
}
```

Results:

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 1.5 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 1.5 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 3 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 3 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 6 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 6 in adjacency circular and threshold 300</p></td>
</tr>
</table>

***

### Low-Pass Filter

The lowpass filter removes small particles according to their widths as specified by a parameter called filter size.

This filter is represented by `public static GrayScaleImage amoebaLowPass(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold, Double timeInterval, Double timeConstant);` method.

For example: Using the lowpass filter in a noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.images.Image2D;
import mmlib4j.images.impl.ImageFactory;
import mmlib4j.utils.AdjacencyRelationByAmoebas;
import mmlib4j.utils.ImageBuilder;

public class AmoebaFilters {		
		public static GrayScaleImage amoebaLowPass(GrayScaleImage img, AdjacencyRelationByAmoebas adj, int threshold, 
				Double timeInterval, Double timeConstant){
			GrayScaleImage imgIntermediary = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
			GrayScaleImage imgLowPassAmoeba = ImageFactory.createGrayScaleImage(img.getDepth(), img.getWidth(), img.getHeight());
			Double pixelLow = timeInterval/(timeConstant+timeInterval);
			for(int pixelP=0; pixelP < img.getSize(); pixelP++){ 
				for(int pixelQ: adj.getAdjacencyPixels(img, threshold, pixelP)){
					imgLowPassAmoeba.setPixel(pixelP,pixelLow.intValue()*img.getPixel(pixelQ-1)+(1-pixelLow.intValue())*imgIntermediary.getPixel(pixelQ-1));
				}
			}
			return imgLowPassAmoeba;
		}
}
```

Results:

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of lowpass filter with radio 1.5 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of lowpass filter with radio 1.5 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of lowpass filter with radio 3 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of lowpass filter with radio 3 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of lowpass filter with radio 6 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of lowpass filter with radio 6 in adjacency circular and threshold 300</p></td>
</tr>
</table>



<!-- ### Dilation

It's a fundamental mathematical morphological operator, this operator is the opositive of erosion, instread of removing pixels from features, a complementary operation and can be used to add pixels.

This filter is represented by `public static GrayScaleImage dilation(GrayScaleImage img, AdjacencyRelation adj)` method.

For example: Using the dilation filter in noisy image.

```java
import mmlib4j.filtering.MorphologicalOperatorsBasedOnSE;
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.AdjacencyRelation;
import mmlib4j.utils.ImageBuilder;
public class Dilation {
    public static void main(String arg[]){		
		GrayScaleImage img;
		img = ImageBuilder.openGrayImage();
		WindowImages.show(img, "Image in");
                GrayScaleImage imgIntermediary = MorphologicalOperatorsBasedOnSE.dilation(img,AdjacencyRelation.getCircular(1.5));
                WindowImages.show(imgIntermediary, "Image out");
    }
}
```
Results:

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/MoOuWRv.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of dilation filter with radio 1.5 in adjacency circular.</p><p> PSNR = 9.8669 dB<br> MSE = 6704.8721<br> SNR = 0.87</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/sNTwQSR.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.<p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of dilation filter with radio 3 in adjacency circular.</p>
<p> PSNR = 8.9969 dB<br> MSE = 8192<br> SNR = 0</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/48Hzvf9.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of dilation filter with radio 6 in adjacency circular. </p>
<p>PSNR = 8.9969 dB<br> MSE = 8192<br> SNR = 0</td>
</tr>
</table>

### Opening

The combination of erosion followed by dilation, openings can be used in some cases to separate touching features.

This filter is represented by `public static GrayScaleImage opening(GrayScaleImage img, AdjacencyRelation adj)` method.


For example: Using the Opening filter in a noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.MorphologicalOperatorsBasedOnSE;
import mmlib4j.utils.AdjacencyRelation;

public class morphologicalOpening {
      public static void main(String arg[]){		
		GrayScaleImage img;
                
		img = ImageBuilder.openGrayImage();
		WindowImages.show(img, "Image in");
                GrayScaleImage imgIntermedian =MorphologicalOperatorsBasedOnSE.erosion(img,AdjacencyRelation.getCircular(1.5));
                WindowImages.show(imgIntermedian, "Image intermedian");
                GrayScaleImage imgOut = MorphologicalOperatorsBasedOnSE.dilation(imgIntermedian, AdjacencyRelation.getCircular(1.5));
		WindowImages.show(imgOut, "Image out");
                
                //alternatively
                WindowImages.show(img, "Image in");
                imgOut =MorphologicalOperatorsBasedOnSE.opening(img,AdjacencyRelation.getCircular(1.5));
                WindowImages.show(imgOut, "Image intermedian");
		
	}
}

```
Results:

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/hAXiBAI.jpg" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of opening filter with radio 1.5 in adjacency circular.</p><p> PSNR = 14.4193 dB<br> MSE = 2350.4497<br> SNR = 5.4224</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/84xHryv.jpg" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.<p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of opening filter with radio 3 in adjacency circular.</p><p> PSNR = 11.0992 dB<br> MSE = 5048.5186<br> SNR = 2.1023</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/mfipcZG.jpg" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of opening filter with radio 6 in adjacency circular.</p><p> PSNR = 8.9969 dB<br> MSE = 8192<br> SNR = 0</p></td>
</tr>
</table>


### Closing

The combination of dilation followed by erosion, the order is change and the results too, instread of removing isolated pixels that are on, the result is to fill in places where isolated pixels are off.

This filter is represented by `public static GrayScaleImage closing(GrayScaleImage img, AdjacencyRelation adj)` method.


For example: Using the Closing filter in a noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.MorphologicalOperatorsBasedOnSE;
import mmlib4j.utils.AdjacencyRelation;

public class morphologicalClosing {
    public static void main(String arg[]){		
            GrayScaleImage img;
            img = ImageBuilder.openGrayImage();
            WindowImages.show(img, "Image in");
            imgOut =MorphologicalOperatorsBasedOnSE.closing(img,AdjacencyRelation.getCircular(1.5));
            WindowImages.show(imgOut, "Image intermedian");
            
    }
}

```
Results:

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/I0b8zjD.jpg" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of closing filter with radio 1.5 in adjacency circular.</p><p> PSNR = 30.0694 dB<br> MSE = 2311.5408<br> SNR = 5.4949</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/QY6UTAl.jpg" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.<p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of closing filter with radio 3 in adjacency circular.</p><p> PSNR = 11.1119 dB<br> MSE = 5033.75<br> SNR = 2.115</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/UOfdBN7.jpg" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of closing filter with radio 6 in adjacency circular.</p><p> PSNR = 8.9969 dB<br> MSE = 8192<br> SNR = 0</p></td>
</tr>
</table>

### asfOpenClose

The Open-Close filter is a strategy compose for open to eliminate union noise in the background and then close to fill subtractive noise in the foreground. These filter use also a technique called alternating sequential filter (ASF) to make open-close filters performed iteratively.

This filter is represented by `public static GrayScaleImage OpenClose(GrayScaleImage img, SimpleLinkedList<AdjacencyRelation>)` method.


For example: Using the asfOpenClose with 1.5 radio in adjacency.

```java
import java.text.DecimalFormat;

import mmlib4j.datastruct.SimpleLinkedList;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.AdjacencyRelation;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.MorphologicalOperatorsBasedOnSE;
import mmlib4j.gui.WindowImages;

public class asfOpenClose {
	public static void main(String[] args) {
		SimpleLinkedList<AdjacencyRelation> teste = new SimpleLinkedList<AdjacencyRelation>();
		GrayScaleImage img = ImageBuilder.openGrayImage();
		GrayScaleImage imgNoised=ImageBuilder.openGrayImage();
		for(int p=0; p < img.getSize(); p++){
			teste.add(AdjacencyRelation.getCircular(1.5));
		}
		GrayScaleImage imgOut = MorphologicalOperatorsBasedOnSE.asfOpenClose(imgNoised,teste);
		WindowImages.show(img, "Image in");
        	WindowImages.show(imgOut, "Image Out"); 
		
	}
}

```
Results:

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of asfOpenClose filter with radio 1.5 in adjacency circular.</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.<p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of asfOpenClose filter with radio 3 in adjacency circular.</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of asfOpenCLose filter with radio 6 in adjacency circular.</p></td>
</tr>
</table>

### asfCloseOpen

Is the same than the Open-Close filter but they are not dual, despite they tend to give similar results. These filter use also a technique called alternating sequential filter (ASF) to make close-open filters performed iteratively.

This filter is represented by `public static GrayScaleImage asfCloseOpen(GrayScaleImage img, AdjacencyRelation adj)` method.


For example: Using the asfCloseOpen with 1.5 radio in adjacency.

```java
import java.text.DecimalFormat;

import mmlib4j.datastruct.SimpleLinkedList;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.AdjacencyRelation;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.MorphologicalOperatorsBasedOnSE;
import mmlib4j.gui.WindowImages;

public class asfCloseOpen {
	public static void main(String[] args) {
		SimpleLinkedList<AdjacencyRelation> teste = new SimpleLinkedList<AdjacencyRelation>();
		GrayScaleImage img = ImageBuilder.openGrayImage();
		GrayScaleImage imgNoised=ImageBuilder.openGrayImage();
		for(int p=0; p < img.getSize(); p++){
			teste.add(AdjacencyRelation.getCircular(1.5));
		}
		GrayScaleImage imgOut = MorphologicalOperatorsBasedOnSE.asfCloseOpen(imgNoised,teste);
		WindowImages.show(img, "Image in");
        	WindowImages.show(imgOut, "Image Out"); 
		
	}
}

```
Results:

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of asfOpenClose filter with radio 1.5 in adjacency circular.</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.<p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of asfOpenClose filter with radio 3 in adjacency circular.</p></td>
</tr>
</table>

<table class="image">
<tr>
<td width=250px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="250px"/></td>
<td width=250px align=center><img src="" alt="The image" width="250px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p>The image that has been corrupted.</p><p> PSNR = 14.5157 dB<br> MSE = 2298.8378<br> SNR = 5.5188</p></td>
<td><p>Result of asfOpenCLose filter with radio 6 in adjacency circular.</p></td>
</tr>
</table>

***

##Quality estimation indexes of a image

Using the `qualityEstimationIndexes` class to calculate the quality estimation indexes of a image.


###MSE

The Mean-squared error is a difference between two images. Supose that an orignal image is f(i,j) and the size of this image is M x N and the processed output image is fout(i,j) with the same size, where i=1,2,...,M and j=1,2,...,N.

Then we have:

![equation](http://i.imgur.com/M6JklY7.jpg)


It's possible to get the MSE of a image to enter with image out and image in parameters, in `public static double mse(GrayScaleImage imgIn,GrayScaleImage imgOut)` method.

These method returns a double result.

For Example: getting the MSE from a reference image to a noisy image

``` java
import java.io.File;
import java.text.DecimalFormat;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;

   public class MSESample {
    public static void main(String[] args) {
        DecimalFormat df = new DecimalFormat("#####.####");

	GrayScaleImage imgIn= ImageBuilder.openGrayImage();
        GrayScaleImage imgOut= ImageBuilder.openGrayImage();
	int sum=0;
        for(int y=0; y < imgIn.getHeight(); y++){
            for(int x=0; x < imgIn.getWidth(); x++){
               int Pout=imgOut.getPixel(x, y);
               int Pin=imgIn.getPixel(x,y);
               sum+=Math.pow((Pout-Pin),2);
            }
        }
        double mse=((double)sum)/(imgIn.getWidth()*imgIn.getHeight());
	System.out.Print("MSE ="+df.format(mse));

	//alternatively
        String snr=df.format(qualityCalc.mse(imgIn, imgOut));
        System.out.Print("MSE ="+mse);
    }
   }

```
###SNR

The SNR  is used in imaging as a physical measure of the sensitivity of a (digital or film) imaging system. Supose that an orignal image is f(i,j) and the size of this image is M x N and the processed output image is fout(i,j) with the same size, where i=1,2,...,M and j=1,2,...,N.

In these index is necessary to calc the SUM that is represented by:

![equation](http://i.imgur.com/LAg46RU.jpg)

So we have:

![equation](http://i.imgur.com/Rqgtkeg.jpg)

It's possible to get the SNR of a image to enter with image out and image in parameters, in `public static double snr(GrayScaleImage imgIn,GrayScaleImage imgOut)` method.

These method returns a double result.

For Example: getting the SNR from a reference image to a noisy image

``` java
import java.text.DecimalFormat;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;

   public class SNRSample {
    public static void main(String[] args) {
	DecimalFormat df = new DecimalFormat("#####.####");
	GrayScaleImage imgIn= ImageBuilder.openGrayImage();
        GrayScaleImage imgOut= ImageBuilder.openGrayImage();
	int sum=0;
        int sum2=0;
        for(int y=0; y < imgIn.getHeight(); y++){
            for(int x=0; x < imgIn.getWidth(); x++){
               int Pout=imgOut.getPixel(x, y);
               int Pin=imgIn.getPixel(x,y);
               sum+=Math.pow((Pout-Pin),2);
               sum2+=Math.pow(Pin,2);
            }
        }
        double snr=10*Math.log10(((double)sum2)/((double)sum));
	System.out.Print("SNR ="+df.format(snr));

 	//alternatively
        String snr=df.format(qualityCalc.snr(imgIn, imgOut));
        System.out.Print("SNR ="+snr);
    }
   }

```

###PSNR

Peak signal-to-noise ratio, often abbreviated PSNR, is an engineering term for the ratio between the maximum possible power of a signal and the power of corrupting noise that affects the fidelity of its representation.

First of all is necessary calculate the MSE to get the PSNR, then we have:

![equation](http://i.imgur.com/JWpSbxh.jpg)

Where ![equation](http://i.imgur.com/FbTf6th.jpg) , k denotes the number of pixel binary bit. If k=8 then amax=255.

It's possible to get the PSNR of a image to enter with image out and image in parameters, in `public static double mse(GrayScaleImage imgIn,GrayScaleImage imgOut)` method.

These method returns a double result.

For Example: getting the PSNR from a reference image to a noisy image

``` java
import java.io.File;
import java.text.DecimalFormat;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;

   public class PSNRSample {
    public static void main(String[] args) {

        DecimalFormat df = new DecimalFormat("#####.####");
	GrayScaleImage imgIn= ImageBuilder.openGrayImage();
        GrayScaleImage imgOut= ImageBuilder.openGrayImage();
	int sum=0;
        for(int y=0; y < imgIn.getHeight(); y++){
            for(int x=0; x < imgIn.getWidth(); x++){
               int Pout=imgOut.getPixel(x, y);
               int Pin=imgIn.getPixel(x,y);
               sum+=Math.pow((Pout-Pin),2);
            }
        }
        double mse=((double)sum)/(imgIn.getWidth()*imgIn.getHeight());
	double a2max=Math.pow(2,imgIn.getDepth())-1;
        double psnr=10*Math.log10(Math.pow(a2max,2)/mse);
	System.out.Print("PSNR = "+df.format(psnr));

	//alternatively
        String psnr=df.format(qualityCalc.psnr(imgIn, imgOut));
        System.out.Print("PSNR = "+psnr);
    }
   }

```

***

Example of a quality estimation indexes of a image in the all filters


``` java

import mmlib4j.datastruct.SimpleLinkedList;
import mmlib4j.filtering.LinearFilters;
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.AdjacencyRelation;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.MorphologicalOperatorsBasedOnSE;

public class noiseFiltering {
	 public static void main(String[] args) {
	    //Enter with 2 images
	    
	    //a reference image
	    GrayScaleImage imgReference= ImageBuilder.openGrayImage();
	    
	    //a corrupted image
	    GrayScaleImage imgCorrupted= ImageBuilder.openGrayImage();
	    
	    //Showing the images
	    WindowImages.show(imgReference,"Image reference");
	    
	    //Showing the corrupted image with the Quality Estimation Indexes
	    WindowImages.show(imgCorrupted,"Image corrupted "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgCorrupted));
	    
	    /*=================================LINEAR FILTERS==================================================*/ 
	    
	    /*MEAN FILTER*/
	    
	    //Doing mean, filtering with 1.5 radio of adjacency
	    GrayScaleImage imgMean15 = LinearFilters.mean(imgCorrupted, AdjacencyRelation.getCircular(1.5));
	    
	    //Doing mean, filtering with 3 radio of adjacency
	    GrayScaleImage imgMean3 = LinearFilters.mean(imgCorrupted,AdjacencyRelation.getCircular(3));
	    
	    //Doing mean, filtering with 6 radio of adjacency
	    GrayScaleImage imgMean6 = LinearFilters.mean(imgCorrupted, AdjacencyRelation.getCircular(6));
		
	    //Showing the mean results with the Quality Estimation Indexes
	    WindowImages.show(imgMean15,"Mean with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgMean15));
	    WindowImages.show(imgMean3,"Mean with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgMean3));
	    WindowImages.show(imgMean6,"Mean with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgMean6));
	    
	    /*MEDIAN FILTER*/
	    
	    //Doing median, filtering with 1.5 radio of adjacency
	    GrayScaleImage imgMedian15 = LinearFilters.median(imgCorrupted, AdjacencyRelation.getCircular(1.5));
	    
	    //Doing median, filtering with 3 radio of adjacency
	    GrayScaleImage imgMedian3 = LinearFilters.median(imgCorrupted,AdjacencyRelation.getCircular(3));
	    
	    //Doing median, filtering with 6 radio of adjacency
	    GrayScaleImage imgMedian6 = LinearFilters.median(imgCorrupted, AdjacencyRelation.getCircular(6));
		
	    //Showing the median results with the Quality Estimation Indexes
	    WindowImages.show(imgMedian15,"Median with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgMedian15));
	    WindowImages.show(imgMedian3,"Median with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgMedian3));
	    WindowImages.show(imgMedian6,"Median with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgMedian6));
	    
	    /*=================================MORPHOLOGICAL FILTERS==================================================*/
	    
	    /*DILATION FILTER*/
	    
	    //Doing dilation, filtering with 1.5 radio of adjacency
	    GrayScaleImage imgDilation15 = MorphologicalOperatorsBasedOnSE.dilation(imgCorrupted, AdjacencyRelation.getCircular(1.5));
	    
	    //Doing dilation, filtering with 3 radio of adjacency
	    GrayScaleImage imgDilation3 = MorphologicalOperatorsBasedOnSE.dilation(imgCorrupted,AdjacencyRelation.getCircular(3));
	    
	    //Doing dilation, filtering with 6 radio of adjacency
	    GrayScaleImage imgDilation6 = MorphologicalOperatorsBasedOnSE.dilation(imgCorrupted, AdjacencyRelation.getCircular(6));
		
	    //Showing the dilation results with the Quality Estimation Indexes
	    WindowImages.show(imgDilation15,"Dilation with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgDilation15));
	    WindowImages.show(imgDilation3,"Dilation with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgDilation3));
	    WindowImages.show(imgDilation6,"Dilation with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgDilation6));
	    
	    /*EROSION FILTER*/
	    
	    //Doing erosion, filtering with 1.5 radio of adjacency
	    GrayScaleImage imgErosion15 = MorphologicalOperatorsBasedOnSE.erosion(imgCorrupted, AdjacencyRelation.getCircular(1.5));
	    
	    //Doing erosion, filtering with 3 radio of adjacency
	    GrayScaleImage imgErosion3 = MorphologicalOperatorsBasedOnSE.erosion(imgCorrupted,AdjacencyRelation.getCircular(3));
	    
	    //Doing erosion, filtering with 6 radio of adjacency
	    GrayScaleImage imgErosion6 = MorphologicalOperatorsBasedOnSE.erosion(imgCorrupted, AdjacencyRelation.getCircular(6));
		
	    //Showing the erosion results with the Quality Estimation Indexes
	    WindowImages.show(imgErosion15,"Erosion with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgErosion15));
	    WindowImages.show(imgErosion3,"Erosion with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgErosion3));
	    WindowImages.show(imgErosion6,"Erosion with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgErosion6));
	    
	    /*OPENING FITER*/
	    
	    //Doing opening, filtering with 1.5 radio of adjacency
	    GrayScaleImage imgOpening15 = MorphologicalOperatorsBasedOnSE.opening(imgCorrupted, AdjacencyRelation.getCircular(1.5));
	    
	    //Doing opening, filtering with 3 radio of adjacency
	    GrayScaleImage imgOpening3 = MorphologicalOperatorsBasedOnSE.opening(imgCorrupted,AdjacencyRelation.getCircular(3));
	    
	    //Doing opening, filtering with 6 radio of adjacency
	    GrayScaleImage imgOpening6 = MorphologicalOperatorsBasedOnSE.opening(imgCorrupted, AdjacencyRelation.getCircular(6));
		
	    //Showing the opening results with the Quality Estimation Indexes
	    WindowImages.show(imgOpening15,"Opening with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgOpening15));
	    WindowImages.show(imgOpening3,"Opening with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgOpening3));
	    WindowImages.show(imgOpening6,"Opening with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgOpening6));
	    
	    /*CLOSING FILTER*/
	    
	    //Doing closing, filtering with 1.5 radio of adjacency
	    GrayScaleImage imgClosing15 = MorphologicalOperatorsBasedOnSE.closing(imgCorrupted, AdjacencyRelation.getCircular(1.5));
	    
	    //Doing closing, filtering with 3 radio of adjacency
	    GrayScaleImage imgClosing3 = MorphologicalOperatorsBasedOnSE.closing(imgCorrupted,AdjacencyRelation.getCircular(3));
	    
	    //Doing closing, filtering with 6 radio of adjacency
	    GrayScaleImage imgClosing6 = MorphologicalOperatorsBasedOnSE.closing(imgCorrupted, AdjacencyRelation.getCircular(6));
		
	    //Showing the closing results with the Quality Estimation Indexes
	    WindowImages.show(imgClosing15,"Closing with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgClosing15));
	    WindowImages.show(imgClosing3,"Closing with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgClosing3));
	    WindowImages.show(imgClosing6,"Closing with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgClosing6));
	    
	    //Doing a list of adjacency for asf filters
	    SimpleLinkedList<AdjacencyRelation> adjList = new SimpleLinkedList<AdjacencyRelation>();
	    
	    //Doing asf filters with 1.5 radio of adjacency
	    for(int p=0; p < imgReference.getSize(); p++){
			adjList.add(AdjacencyRelation.getCircular(1.5));
		}
		GrayScaleImage imgasfOpenClose15 = MorphologicalOperatorsBasedOnSE.asfOpenClose(imgCorrupted,adjList);
		GrayScaleImage imgasfCloseOpen15 = MorphologicalOperatorsBasedOnSE.asfCloseOpen(imgCorrupted,adjList);
	    
		//remove all of the list
		if(!adjList.isEmpty()){
			for(int p=0;p<imgReference.getSize();p++){
				adjList.removeFirstElement();
			}
		}
		
		//doing the list again
	    for(int p=0; p < imgReference.getSize(); p++){
			adjList.add(AdjacencyRelation.getCircular(3));
		}
	    
	    //Doing asf filters with 3 radio of adjacency
		GrayScaleImage imgasfOpenClose3 = MorphologicalOperatorsBasedOnSE.asfOpenClose(imgCorrupted,adjList);
		GrayScaleImage imgasfCloseOpen3 = MorphologicalOperatorsBasedOnSE.asfCloseOpen(imgCorrupted,adjList);
		//remove all of the list
		if(!adjList.isEmpty()){
			for(int p=0;p<imgReference.getSize();p++){
				adjList.removeFirstElement();
			}
		}
		
	    //Doing the list again
	    for(int p=0; p < imgReference.getSize(); p++){
			adjList.add(AdjacencyRelation.getCircular(6));
		}
	    
	    //Doing asf filters with 6 radio of adjacency
		GrayScaleImage imgasfOpenClose6 = MorphologicalOperatorsBasedOnSE.asfOpenClose(imgCorrupted,adjList);
		GrayScaleImage imgasfCloseOpen6 = MorphologicalOperatorsBasedOnSE.asfCloseOpen(imgCorrupted,adjList);
	 
            //Showing all the asf filters with the Quality Estimation Indexes
	    WindowImages.show(imgasfOpenClose15,"asfOpenClose with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgasfOpenClose15));
	    WindowImages.show(imgasfCloseOpen15,"asfCloseOpen with 1.5 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgasfCloseOpen15));
	    WindowImages.show(imgasfOpenClose3,"asfOpenClose with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgasfOpenClose3));
	    WindowImages.show(imgasfCloseOpen3,"asfCloseOpen with 3 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgasfCloseOpen3));
	    WindowImages.show(imgasfOpenClose6,"asfOpenClose with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgasfOpenClose6));
	    WindowImages.show(imgasfCloseOpen6,"asfCloseOpen with 6 radio of adjacency "+qualityEstimationIndexes.getQualityIndexes(imgReference,imgasfCloseOpen6));
	 }
}


```
-->

