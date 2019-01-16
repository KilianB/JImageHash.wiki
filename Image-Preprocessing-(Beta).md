Sometimes you may wish to alter the images before they are hashed by applying filters like 
gaussian blur, box blur, sharpening ....

````Java
HashingAlgorithm pHash = new PerceptiveHash(32);
//Some examples of filters...
pHash.addFilter(Kernel.gaussianFilter(5, 5, 5));
pHash.addFilter(new MedianFilter(4,4));
pHash.addFilter(new SobelFilter(0.7));
//Or add your custom kernel masks ...
````

<b>Note:</b> Image preprocessing currently is a rough part of the module and may be improved over time. Preprocessing
each image in full resolution carries a major performance penalty, therefore it should be evaluated carefully if this step is really worth the effort. Most of the times filter do not improve the performance of hashing algorithms due to the fact that a lot of the effect is lost during reszing at a later stage.

<p> Alternatively take a look at <a href="/src/main/java/com/github/kilianB/hashAlgorithms/AverageKernelHash.java">AverageKernelHash</a> to see how to apply
kernels to the rescaled image. </p>

Here are some of the available filters:

<table>
	<tr><th>Filter</th> 			<th>Original</th> <th>Output</th> </tr>
	<tr><td>MedianKernel</td>	<td><img widht=300 height=300 src="https://user-images.githubusercontent.com/9025925/49190756-ec892680-f373-11e8-95aa-4ebe8c020e87.png"/></td>	<td><img width=300 height=300 src= "https://user-images.githubusercontent.com/9025925/49190670-a5029a80-f373-11e8-9c8f-3f4347a3ca6d.png"/></td></tr>
	<tr><td>Gaussian</td>	<td><img width=300 height=300 src="https://user-images.githubusercontent.com/9025925/49189543-11c76600-f36f-11e8-838c-b0e284a2a8a1.png"/></td>	<td><img width=300 height=300 src="https://user-images.githubusercontent.com/9025925/49189613-60750000-f36f-11e8-9914-9c385e9b0b4d.png"/></td></tr>
	<tr><td>Sobel</td>	<td><img width=300 height=300 src="https://user-images.githubusercontent.com/9025925/49189543-11c76600-f36f-11e8-838c-b0e284a2a8a1.png"/></td>	<td><img width=300 height=300 src="https://user-images.githubusercontent.com/9025925/49189448-b2695600-f36e-11e8-93a3-e842c1a2e632.png" /></td></tr>
</table>