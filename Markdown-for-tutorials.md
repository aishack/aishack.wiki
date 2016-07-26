All the standard markdown syntax works for tutorials. In addition, there are specific tags to make your tutorial visually pop.

### Highlight special information
You can highlight bits of information with the following three tags: `tut-success`, `tut-warn` and `tut-alert`. Here are a few examples:

    !!tut-success!An edge is always perpendicular to the gradient direction. Intensities do not change along an edge - they change _across_ the edge!!
    !!tut-warn|I assume you know how the algorithm works. If not, read up about [the Canny edge detector algorithm](/tutorials/the-canny-edge-detector/)!!!
    !!tut-alert|The OpenCV Canny algorithm produces slightly different results. I'm not sure why that happens. If you figure out why, do let me know!!!

This parses into:

![](https://raw.githubusercontent.com/aishack/aishack/master/original/wiki/box-success.png)
![](https://raw.githubusercontent.com/aishack/aishack/master/original/wiki/box-warn.png)
![](https://raw.githubusercontent.com/aishack/aishack/master/original/wiki/error-box.png)

### Images with captions
Add images the usual markdown way. In the next line, add a `: <caption>` to create a caption

    ![The neighbors while computing canny edges](/static/img/tut-possible-neighbors.jpg)
    : Possible directions of an edge

This parses into:

![](https://raw.githubusercontent.com/aishack/aishack/master/original/wiki/image-caption.png)

### Latex mode
Full latex support is available to help write complex mathematical equations. In-line math mode should look like: $x = e^7 + 3$ and Text mode should be used with @\begin{align*}x &= 5\end{align*}@.