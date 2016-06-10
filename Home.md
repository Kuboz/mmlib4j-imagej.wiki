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

For example: Using the highpass filter in a image.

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
<td width=275px align=center><img src="http://i.imgur.com/CtylQZI.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 1 in adjacency circular and threshold 100</p></td>
</tr>
</table>
<table class="image">
<tr>
<td width=275px align=center><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/JeoXWhA.jpg" alt="The image" width="275px"/></td>
<td width=275px align=center><img src="http://i.imgur.com/4t9vP2Z.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of highpass filter with radio 1 in adjacency circular and threshold 300</p></td>
</tr>
</table>

<!--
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

-->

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
<td width=275px align=center><img src="http://i.imgur.com/yRpd1VV.jpg" alt="The image" width="275px"/></td>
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
<td width=275px align=center><img src="http://i.imgur.com/GEWCYme.jpg" alt="The image" width="275px"/></td>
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
<td width=275px align=center><img src="http://i.imgur.com/uGlYs2Z.jpg" alt="The image" width="275px"/></td>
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
<td width=275px align=center><img src="http://i.imgur.com/EwvoQHP.jpg" alt="The image" width="275px"/></td>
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
<td width=275px align=center><img src="http://i.imgur.com/xLBBfwc.jpg" alt="The image" width="275px"/></td>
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
<td width=275px align=center><img src="http://i.imgur.com/XUS4WWG.jpg" alt="The image" width="275px"/></td>
</tr>
<tr>
<td><p align=center>The reference image</p></td>
<td><p align="center">Noisy picture</p></td>
<td><p>Result of lowpass filter with radio 6 in adjacency circular and threshold 300</p></td>
</tr>
</table>

