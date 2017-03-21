### Image Segmentation

[Image segmentation](http://en.wikipedia.org/wiki/Image_segmentation) is
tipically used to locate objects and boundaries (lines, curves, etc.) in images.
The simplest technique to achieve image segmentation is
called *thresholding*, where pixel intensities are set to 0 or 1 depending if
their original value is above or below a threshold.

As an example, let's load an image in gray scale and then apply a threshold:

```clojure
(require '[eye-boof.core :refer :all]
         '[eye-boof.visualization :refer [show-image render-binary]])

(def gray-img (-> "http://png-3.vector.me/files/images/8/0/807142/realistic_vector_eye_thumb.jpg"
                  (java.net.URL.)
                  load-image->gray-u8))

(-> (threshold gray-img 100 true)
    (render-binary true)
    show-image)
```

Note that `threshold` makes intensities below 100 to become 1 and the rest to
become 0. `render-binary` usually makes 0 to become white and 1 to become black,
but we are telling it to invert the procedure, e.i., zeros (original intensities
above 100) become black and ones (intensities below 100) become white.

![black-white eye](http://i58.tinypic.com/105nxwk.png)

Another interesting way of calculating a global threshold for an image is using
[Otsu's method](https://en.wikipedia.org/wiki/Otsu's_method). The algorithm
assumes the intensities follow a bi-modal histogram representing the background
and the foreground, calculating the optimal threshold so that their intra-class
variance is minimal.

``` clojure
(let [otsu-f #(otsu-threshold % 0 255)]
  (-> (threshold-f gray-img otsu-f true)
      (render-binary true)
      show-image))
```

![otsu eye](./images/eye_otsu.png)
