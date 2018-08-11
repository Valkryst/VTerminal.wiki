If your issues are not resolved by the information on this page, then please open a GitHub issue and describe your problem. Determining the cause of your render issues may be helped by running your program with the `java -jar myprogram.jar -Dsun.java2d.trace=log,verbose` and including the console output in your report.

---

In some cases, when the Direct3D render pipeline is used, Full-Screen Exclusive Mode will either show a black or grey screen. This issue can easily be resolved.

### Solution #1 - Update the JRE

Uninstall all previous versions of the JRE, then install the latest version from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

### Solution #2 - Changing the Direct3D Rasterizer

This mainly applies to Windows.

There are a number of [Direct3D rasterizers](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/java2dpipeline003.html) which you can use, they are *ref*, *rgb*, *hal*, and *tcl*. 

To change the rasterizer, simply create an Environment Variable called *J2D_D3D_RASTERIZER* and set it equal to *ref*, *rgb*, *hal*, or *tcl*. 

I've had good results with both *hal* and *tcl*, and this solution will generally resolve any render issues you might encounter.

### Solution #3 - Disabling Direct3D & Enabling OpenGL

With Java2D, there are three main render pipelines. They are Java2D, OpenGL, and Direct3D.

You can perform this step VIA program arguments or code. To do this VIA arguments, simply run your program with the `java -jar myprogram.jar -Dsun.java2d.d3d=false -Dsun.java2d.opengl=true`. To do this VIA code, you'll want to have the following statements at the beginning of your program, before anything else.

```java
System.setProperty("sun.java2d.d3d", "false");
System.setProperty("sun.java2d.opengl", "true");
```

### Solution #4 - Disabling Direct3D & Disabling OpenGL

As with the previous solution, you can perform this step VIA program arguments or code. To do this VIA arguments, simply run your program with the `java -jar myprogram.jar -Dsun.java2d.d3d=false -Dsun.java2d.opengl=false`. To do this VIA code, you'll want to have the following statements at the beginning of your program, before anything else.

```java
System.setProperty("sun.java2d.d3d", "false");
System.setProperty("sun.java2d.opengl", "false");
```

**Your performance may seriously degrade when using Java2D without Direct3D or OpenGL.**

### Solution #5 - Ensure Only Fullscreen or Windowed Mode Is Used

Ensure that you're not running the same Screen in both Fullscreen and Windowed mode at the same time.

---

If your OS is a Windows variant and larger font sizes such as 16pt, 18pt, and 20pt are extremely large on your screen, then you may have your UI scaling set to a value above 100%.

### Solution #1 - Windows Settings

The easiest solution is to set Windows' UI scaling to 100%. See the following links for pointers on how to change the scale value. You should restart your computer after making the change.

* [Windows 7](https://technet.microsoft.com/en-us/library/ff629368.aspx)
* [Windows 8](https://www.itprotoday.com/windows-server/hands-windows-81-desktop-display-scaling)
* [Windows 10](https://www.pcworld.com/article/2953978/displays/use-windows-10s-individual-display-scaling-to-perfect-your-multi-monitor-setup.html)

### Solution #2 - Java CLI Flag

If you don't want to alter Windows' UI scale, then you can add the *-Dsun.java2d.uiScale=1.0* command-line flag when running your Jar. It can be set in both Eclipse and IntelliJ, but you can also run the Jar with the *java -jar -Dsun.java2d.uiScale=1.0 filename.jar*.

---

If your OS is a Linux variant and you're experiencing slowness or stuttering, then enabling Toolkit Sync in the `Screen` class may resolve your issues. Setting the `Screen`'s `useToolkitSyncInRenderLoop` variable to `true` will cause `Toolkit.getDefaultToolkit().sync();` to be called on every call to the `Screen`'s `draw()` function.

This solution may *slightly* impact render performance as it has been reported that `Toolkit.getDefaultToolkit().sync();` can eat up a number of CPU cycles.

---