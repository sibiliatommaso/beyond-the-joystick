---
id: 

title: 'Optical Flow for Space Robotics: From Pixel Motion to Obstacle Detection'
date: '2026-12-10T12:00:00+01:00'
author: 'Beyond The Joystick'
description: 'How planetary rovers use optical flow, Lucas–Kanade feature tracking, the focus of expansion and time-to-contact to interpret terrain motion.'
excerpt: 'Explore how optical flow turns consecutive rover camera images into motion cues for visual navigation, obstacle awareness and autonomous driving.'
layout: post
guid: 'https://beyondthejoystick.space/?p=0' # TODO: replace with the final WordPress GUID if your importer requires it
slug: optical-flow-space-robotics-visual-obstacle-detection
image: /images/mare-lunar-rover-lucas-kanade-feature-tracking-cover.png
categories:
  - 'Core Concepts'
  - 'Algorithms & AI'
  - 'Sensors & Hardware'
tags:
  - 'Optical Flow'
  - 'Lucas-Kanade'
  - 'Visual Odometry'
  - 'Computer Vision'
  - 'Obstacle Detection'
  - 'Autonomous Navigation'
  - 'Planetary Robotics'
  - 'MARE Lunar Rover Simulator'
  - 'ROS 2'
format: false
---

<!-- wp:paragraph -->
<p>Imagine a rover approaching a field of rocks on the Moon. The vehicle cannot rely on a human operator watching a live video feed and steering around every hazard: communication with Earth is delayed, bandwidth is limited, and the rover must make local decisions. Its cameras, however, continuously observe how the terrain moves across the image as the vehicle drives.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This apparent movement is called <strong>Optical Flow</strong>. By comparing consecutive camera frames, a rover can estimate the direction and speed of visual motion, identify patterns linked to its own movement, and derive useful cues about nearby terrain. Optical Flow does not automatically tell the rover what an object is or guarantee that a path is safe. It is a lightweight source of motion information that can support a wider perception and navigation system.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The need for onboard autonomy is not theoretical. NASA's <a href="https://www.nasa.gov/centers-and-facilities/jpl/nasas-perseverance-rover-completes-first-ai-planned-drive-on-mars/" target="_blank" rel="noopener">January 2026 report on Perseverance's first AI-planned drives</a> describes how vision-capable AI was used to analyse terrain information and generate rover waypoints. Optical Flow is a different, more classical computer-vision technique, but it addresses a related engineering question: how can a mobile robot extract useful information from its own visual observations?</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In this first article, we will move from the mathematical definition of image motion to the practical ideas behind feature tracking, the Focus of Expansion and Time-to-Contact. The second part of this series will focus on implementation trade-offs, environmental limitations and sensor fusion.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Before working with motion between frames, it is worth understanding the geometry of the camera itself. The companion article <a href="/rover-camera-calibration-mathematics/">Rover Camera Calibration: The Mathematics of Space Vision</a> explains the pinhole model, camera intrinsics, extrinsics and lens distortion. You can also experiment with those concepts in the <a href="/labs/camera-geometry-playground-opencv/">Camera Geometry Playground</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/images/optical-flow-space-robotics-overview-infographic.png" alt="Scientific overview of optical flow for space robotics, showing consecutive rover camera frames, motion vectors, the focus of expansion, time-to-contact, and sparse versus dense optical flow"/><figcaption class="wp-element-caption">Figure 1 — Optical Flow connects apparent pixel motion with visual navigation concepts such as the Focus of Expansion and Time-to-Contact. The diagram is a conceptual overview, not a measured result from a rover experiment.</figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2 class="wp-block-heading">What Is Optical Flow?</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Optical Flow describes the apparent motion of brightness patterns between two consecutive images. Let a camera capture an image <em>I</em> at time <em>t</em>, then capture another image a short time later. A visible point that was located at pixel coordinates (x, y) may now appear at (x + Δx, y + Δy).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The displacement of that point can be represented by a two-dimensional vector. Across many points in the image, these vectors form an <strong>optical flow field</strong>. Each vector describes image-plane motion, not necessarily the true three-dimensional velocity of an object. The apparent flow is influenced by both the movement of the camera and the movement of objects in the scene.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This distinction is essential for a rover. When the vehicle moves forward, stationary rocks and terrain features appear to move across the camera image. The algorithm observes that image motion and uses its structure to infer useful information about the rover's motion relative to the environment.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">The Brightness Constancy Assumption</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Many classical Optical Flow methods begin with the <strong>brightness constancy assumption</strong>: over a short interval, the same visual point is assumed to retain approximately the same image intensity as it moves from one frame to the next.</p>
<!-- /wp:paragraph -->

<div class="math-block">{{< mathblock >}} I(x,y,t) = I(x+\Delta x, y+\Delta y, t+\Delta t) {{< /mathblock >}}</div>

<!-- wp:paragraph -->
<p>Using a first-order Taylor expansion and dividing by the time interval gives the Optical Flow Constraint Equation:</p>
<!-- /wp:paragraph -->

<div class="math-block">{{< mathblock >}} I_x u + I_y v + I_t = 0 {{< /mathblock >}}</div>

<!-- wp:paragraph -->
<p>Here, <em>I<sub>x</sub></em> and <em>I<sub>y</sub></em> are the spatial image gradients, <em>I<sub>t</sub></em> is the temporal intensity change, and <em>u</em> and <em>v</em> are the horizontal and vertical components of image velocity. The equation provides one constraint for two unknown motion components, so a single pixel does not contain enough information to determine the complete flow vector.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">The Aperture Problem</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>This ambiguity is known as the <strong>Aperture Problem</strong>. When a small region of an image contains a straight edge, the local motion perpendicular to the edge can be estimated, but motion along the edge remains ambiguous. A rover camera looking at a long, uniform rock edge may therefore provide insufficient local information to determine the full direction of movement.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Classical algorithms address this problem by adding assumptions about neighbouring pixels or image regions. The Lucas–Kanade method, for example, assumes that pixels inside a small neighbourhood share approximately the same motion and solves for the best-fitting displacement across that neighbourhood.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Lucas–Kanade: Tracking Features Between Frames</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The <strong>Lucas–Kanade method</strong> is a local, gradient-based technique for estimating image displacement. It was introduced by Bruce D. Lucas and Takeo Kanade in their 1981 paper, <a href="https://idl.uw.edu/living-papers-paper/lucas-kanade/" target="_blank" rel="noopener">An Iterative Image Registration Technique with an Application to Stereo Vision</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Instead of trying to calculate motion independently for every pixel, sparse Lucas–Kanade tracks selected image features. For each feature, it examines a local window and assumes that the pixels inside that window undergo similar displacement. The resulting set of equations is generally over-determined, so the displacement is estimated using a least-squares solution.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In a typical implementation, a feature detector first selects trackable points. <strong>Shi–Tomasi corner detection</strong> is a common choice because corners contain intensity variation in more than one direction and are generally more informative for tracking than points on a single straight edge. Lucas–Kanade then estimates where those features have moved in the next frame.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>When the displacement between frames is larger than the local search window can handle, a pyramidal implementation can help. The images are processed at multiple resolutions: large apparent movements at the original resolution become smaller movements at coarser pyramid levels, allowing the algorithm to refine the estimate progressively.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>OpenCV provides this workflow through <code>cv.goodFeaturesToTrack()</code> and <code>cv.calcOpticalFlowPyrLK()</code>. Its official <a href="https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html" target="_blank" rel="noopener">Optical Flow tutorial</a> demonstrates sparse Lucas–Kanade tracking and also introduces dense Farnebäck flow.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Sparse vs. Dense Optical Flow</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>There are two broad ways to represent image motion. <strong>Sparse Optical Flow</strong> estimates movement for selected points, while <strong>Dense Optical Flow</strong> estimates a motion vector for most or all pixels in the image.</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list">
<!-- wp:list-item -->
<li><strong>Sparse flow — Lucas–Kanade:</strong> tracks a limited set of selected features. It can be computationally economical when a relatively small number of reliable points is sufficient, making it attractive for resource-constrained systems.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li><strong>Dense flow — Farnebäck:</strong> estimates a more complete motion field across the image using polynomial expansion. It can reveal motion patterns in regions where no explicit corner features were selected, but generally requires more computation and memory than tracking a small feature set.</li>
<!-- /wp:list-item -->
</ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>Neither approach is universally better. Sparse flow is useful when the goal is to track stable landmarks or estimate camera motion from selected features. Dense flow can be useful when the spatial distribution of image motion matters across a larger part of the scene. The appropriate method depends on the processor budget, frame rate, camera resolution and downstream navigation task.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Farnebäck's method is described in the 2003 paper <a href="https://doi.org/10.1007/3-540-45103-X_50" target="_blank" rel="noopener">Two-Frame Motion Estimation Based on Polynomial Expansion</a>. The OpenCV tutorial provides practical examples of both approaches.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">From Pixel Motion to Obstacle Awareness</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Optical Flow becomes especially interesting when the camera is mounted on a moving rover. Even if the rocks and terrain are stationary, they appear to move in the image as the rover advances. The geometry of this apparent motion contains information about the rover's direction of travel and the relative proximity of visible surfaces.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Nearby objects often generate larger image displacements than distant objects under the same translational camera motion. A rock close to the rover can therefore produce a faster-moving image pattern than a distant ridge. This is a useful cue for obstacle awareness, although it is not a direct measurement of metric distance by itself.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">The Focus of Expansion (FOE)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>When a camera moves forward through a mostly static scene, the flow vectors tend to diverge from a point in the image called the <strong>Focus of Expansion (FOE)</strong>. Under ideal forward translation, the FOE corresponds approximately to the image location in the direction of camera travel. The flow field around it helps describe the rover's heading relative to the observed terrain.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The FOE must be interpreted carefully. Camera rotation, suspension motion, uneven terrain, moving objects and errors in camera calibration can shift or distort the apparent flow pattern. A rover therefore needs to separate rotational and translational components, or otherwise compensate for them, before relying on the FOE as a navigation cue.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Time-to-Contact (TTC)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Another useful quantity is <strong>Time-to-Contact</strong> (TTC), an estimate of how long remains before the camera reaches a surface or obstacle if the current relative motion continues. Under suitable assumptions, TTC can be estimated from the rate at which an object's angular size expands in the image:</p>
<!-- /wp:paragraph -->

<div class="math-block">{{< mathblock >}} \mathrm{TTC} \approx \frac{\theta}{\dot{\theta}} {{< /mathblock >}}</div>

<!-- wp:paragraph -->
<p>Here, <em>θ</em> is the object's angular size and <em>θ̇</em> is its rate of angular expansion. For example, if an obstacle subtends approximately 4° and its angular size is increasing at 2° per second, the simple estimate is about 2 seconds.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This is an illustrative approximation, not a universal collision formula. It assumes that the observed expansion is caused by approach and that the relative motion is sufficiently stable over the measurement interval. Camera rotation, obstacle shape, lateral motion and changing rover speed can affect the estimate. TTC also does not tell the rover whether the object is actually in its planned wheel path. It should therefore be treated as one input to a broader hazard assessment, not as a standalone braking command.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Research on optical-flow-based navigation has explored the use of the FOE and time-to-contact for mobile robots. For a deeper technical treatment, see the paper <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC3916774/" target="_blank" rel="noopener">Asynchronous Visual Event-Based Time-to-Contact</a>, which discusses the relationship between forward motion, flow divergence and TTC.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">A Practical Example: Lucas–Kanade Features in the MARE Lunar Rover Simulator</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>To connect the theory with a rover-like environment, the visual examples in this article were generated using the <a href="https://raulcastar.me/mare/" target="_blank" rel="noopener"><strong>MARE Lunar Rover Simulator</strong></a>. MARE is an open-source simulation suite for lunar rover perception and autonomy built around Unreal Engine 5 and ROS 2. It includes simulated rover cameras and challenging lunar terrain with rocks, craters and long shadows.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The two images below are intended to be read together: the first shows the earlier feature locations, while the second shows the corresponding tracked features after the camera has moved. Keeping the same feature identities and colours across both images makes it easier to see which points have moved, which have remained stable, and which tracks may have been lost.</p>
<!-- /wp:paragraph -->

<!-- wp:columns {"className":"optical-flow-comparison"} -->
<div class="wp-block-columns optical-flow-comparison">
<!-- wp:column -->
<div class="wp-block-column">
<!-- wp:image {"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/images/mare-lunar-rover-lucas-kanade-feature-tracking-cover.png" alt="Earlier MARE lunar rover simulator camera frame with selected Lucas–Kanade feature points"/><figcaption class="wp-element-caption"><strong>Frame A — Previous observation.</strong> Selected visual features at time <em>t</em>, before the next image is processed.</figcaption></figure>
<!-- /wp:image -->
</div>
<!-- /wp:column -->
<!-- wp:column -->
<div class="wp-block-column">
<!-- wp:image {"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/images/mare-lunar-rover-lucas-kanade-feature-tracking-frame-b.png" alt="Next MARE lunar rover simulator camera frame showing the corresponding Lucas–Kanade tracked feature points"/><figcaption class="wp-element-caption"><strong>Frame B — Current observation.</strong> The same features after their estimated displacement between consecutive frames.</figcaption></figure>
<!-- /wp:image -->
</div>
<!-- /wp:column -->
</div>
<!-- /wp:columns -->

<!-- wp:paragraph -->
<p><em>Image credit:</em> Simulation imagery generated with MARE (Modular Autonomy and Rendering Environment), by Raúl Castilla Arquillo and Miguel Olivares-Mendez. Visit the <a href="https://raulcastar.me/mare/" target="_blank" rel="noopener">MARE project page</a> for project information, code and dataset details.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Tip for reading the comparison:</strong> the two panels should show the same camera viewpoint sequence and use consistent colours for corresponding feature IDs. If you add motion vectors or line segments, draw each vector from its previous location to its new location. This makes the displacement visible without implying that every tracked point is an obstacle.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This is also a natural starting point for a future hands-on Lab Breakdown: load consecutive simulator frames, detect Shi–Tomasi corners, track them with <code>cv.calcOpticalFlowPyrLK()</code>, reject failed tracks and visualise the remaining displacement vectors. The algorithm's parameters and failure cases can then be explored using the same terrain imagery.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">What Optical Flow Can — and Cannot — Tell a Rover</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Optical Flow can provide a rover with image-space motion cues, support estimates of camera movement, highlight regions with unusually high apparent motion and contribute to time-to-contact or heading estimation. It is particularly attractive as a complementary perception method because it can operate directly on camera images without requiring a full semantic understanding of every object.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>However, Optical Flow is not a complete obstacle detector. A flow vector does not identify whether a feature belongs to a rock, a shadow boundary or a moving particle. It does not automatically provide absolute depth, and a misleading flow field can arise when the image has low texture, changing illumination, motion blur, vibration or repetitive patterns. Monocular flow alone also cannot generally recover metric scale without additional assumptions or measurements.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For a robust rover, Optical Flow is best treated as one element in a perception pipeline. It can complement stereo depth, inertial measurements, wheel odometry, visual odometry and terrain maps. Our article <a href="/rover-perception-systems/">Rover Perception Systems: How LiDAR, Stereo Vision, and IMUs Work Together</a> explores how different sensors contribute to a more complete understanding of the environment.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>There is also a direct connection with mobility estimation. In <a href="/rover-slip-estimation-on-lunar-sand-lab-test/">Rover Slip Estimation on Lunar Sand: Lab Test</a>, visual motion can be compared with wheel-encoder measurements to help identify the difference between wheel rotation and actual rover movement.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Conclusion: Motion Is Useful, but Context Is Essential</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Optical Flow turns a sequence of camera images into a field of apparent motion. The brightness constancy assumption leads to the Optical Flow Constraint Equation; Lucas–Kanade uses local image gradients to track selected features; and the structure of the resulting flow can reveal information about camera heading and the relative approach of visible surfaces.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For planetary rovers, these capabilities can support visual navigation and obstacle awareness without requiring every image to be interpreted by a heavyweight recognition system. But the method has assumptions and failure modes, and its output should be combined with other sensing and navigation information before the rover makes safety-critical decisions.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In Part 2, we will look at the engineering constraints that shape a practical implementation: limited onboard computing power, energy budgets, changing illumination, dust, vibration, monocular depth ambiguity and sensor fusion. The goal is to understand not only how Optical Flow works, but when it remains useful on a real robotic platform.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Have you experimented with Lucas–Kanade tracking on rover or outdoor imagery? Which conditions caused the most feature loss: low texture, shadows, vibration or large inter-frame motion? Share your experience in the comments.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Related Reading on Beyond the Joystick</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list">
<!-- wp:list-item -->
<li><a href="/rover-camera-calibration-mathematics/">Rover Camera Calibration: The Mathematics of Space Vision</a> — understand the camera geometry that underpins image-based navigation.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li><a href="/the-20-minute-lag-the-why-we-cant-just-joystick-mars-rovers/">The 20-Minute Lag: Why We Can’t Just ‘Joystick’ Mars Rovers</a> — why planetary rovers need onboard autonomy.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li><a href="/rover-perception-systems/">Rover Perception Systems: How LiDAR, Stereo Vision, and IMUs Work Together</a> — how complementary sensors help build a more reliable picture of the terrain.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li><a href="/rover-slip-estimation-on-lunar-sand-lab-test/">Rover Slip Estimation on Lunar Sand: Lab Test</a> — compare camera-derived motion with wheel measurements.</li>
<!-- /wp:list-item -->
</ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">FAQ (People Also Ask)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><strong>What is Optical Flow in computer vision?</strong> Optical Flow is the apparent motion of image brightness patterns between consecutive frames. It is commonly represented as a two-dimensional vector field that describes how image points move from one frame to the next.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>What is the Lucas–Kanade algorithm used for?</strong> Lucas–Kanade estimates the displacement of selected image features between frames by assuming that pixels in a small local neighbourhood share approximately the same motion. It is widely used for sparse feature tracking and visual motion estimation.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>What is the difference between sparse and dense Optical Flow?</strong> Sparse Optical Flow estimates motion for selected points, while dense Optical Flow estimates motion across most or all pixels. Sparse methods can be more economical when only reliable feature tracks are needed; dense methods provide a more complete motion field but can require more computation.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>What is the Focus of Expansion?</strong> The Focus of Expansion is the point in an image from which optical flow vectors appear to diverge during ideal forward camera translation through a static scene. It provides a cue about the direction of camera travel.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Can Optical Flow detect obstacles on its own?</strong> Not reliably. Optical Flow describes apparent image motion; it does not identify object classes or guarantee that a moving image region is a hazard. It is best combined with depth sensing, terrain analysis and other navigation data.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Technical References and Further Reading</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list">
<!-- wp:list-item -->
<li>Lucas, B. D., and Kanade, T. (1981). <a href="https://idl.uw.edu/living-papers-paper/lucas-kanade/" target="_blank" rel="noopener">An Iterative Image Registration Technique with an Application to Stereo Vision</a>.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li>OpenCV Documentation. <a href="https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html" target="_blank" rel="noopener">Optical Flow: Lucas–Kanade and Farnebäck methods</a>.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li>Farnebäck, G. (2003). <a href="https://doi.org/10.1007/3-540-45103-X_50" target="_blank" rel="noopener">Two-Frame Motion Estimation Based on Polynomial Expansion</a>.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li>NASA Jet Propulsion Laboratory (January 30, 2026). <a href="https://www.nasa.gov/centers-and-facilities/jpl/nasas-perseverance-rover-completes-first-ai-planned-drive-on-mars/" target="_blank" rel="noopener">NASA’s Perseverance Rover Completes First AI-Planned Drive on Mars</a>.</li>
<!-- /wp:list-item -->
<!-- wp:list-item -->
<li>MARE Project. <a href="https://raulcastar.me/mare/" target="_blank" rel="noopener">MARE: Lunar Rover Simulation Suite</a>.</li>
<!-- /wp:list-item -->
<!-- /wp:list -->
