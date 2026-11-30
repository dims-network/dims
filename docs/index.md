# DIMS Dashboard

*Dynamic Interaction and Multimodal Signals*

## See the moments behind your data.

What does a sudden peak in your time series correspond to? What happens before and after a meaningful transition? When multiple signals move together, what underlying process might they reflect?

The **DIMS Dashboard** is an open-source, interactive platform for exploring, visualizing, and interpreting multimodal dynamic data (e.g., neural activity, physiological responses, body movements, facial expressions, eye gaze, speech and language). By bringing quantitative time series together with synchronized video, transcripts, and annotations, DIMS helps you move seamlessly between computational patterns and the real-world phenomena they capture.

**Click on a signal. Explore the corresponding moment. Discover what your data mean.**

[Explore a live dashboard](https://dims-network.github.io/case-demo/){ .md-button .md-button--primary }
[Build your own dashboard (no coding required)](tutorial.md){ .md-button }

<figure class="demo" markdown="1">
  <video src="images/DIMSdemo.mp4" poster="images/DIMSdemo-poster.jpg"
         autoplay loop muted playsinline controls
         aria-label="A DIMS dashboard: clicking a point in the time series jumps the video to that moment."></video>
  <figcaption>Select any moment in your time series to instantly preview the
    corresponding video segment, transcript, and co-occurring signals.</figcaption>
</figure>

## Why DIMS?

Human experiences and interactions unfold moment by moment, across multiple modalities and timescales. Yet traditional analytical approaches often reduce these rich dynamics to averages, summary statistics, or isolated signals. In doing so, we risk overlooking the very processes we seek to understand.

Even when sophisticated computational methods identify meaningful patterns, researchers are often left with a fundamental question: **What was actually happening at that moment?**

DIMS bridges the gap between computational measurements and the phenomena they are intended to capture, opening new possibilities for scientific discovery.

## DIMS in action

Our published methodological demonstrations illustrate how DIMS can be applied to different research questions:

- **Interpersonal interaction:** Exploring how fluctuations in inter-brain synchrony correspond to verbal and nonverbal engagement during conversation.
- **Media processing:** Examining how multimodal physiological responses unfold during advertisement viewing and contribute to the interpretation of emotional dynamics.

Read our publications in [*CogSci Proceedings*](https://escholarship.org/uc/item/8gg7474j) and [*Communication Methods and Measures*](https://www.tandfonline.com/doi/full/10.1080/19312458.2026.2740465) for case studies, methodological discussions, and practical tutorials.

## Who is DIMS for?

Anyone studying dynamic processes through time-series data, using qualitative methods, quantitative methods, or both.

From how people interact, learn, and move to how they think, feel, and respond to their environments, DIMS provides a shared space for examining these processes as they unfold.

DIMS works across modalities, disciplines, and methodological traditions. All you need to get started is time-aligned data, with or without video.

!!! note "What DIMS does not do"

    DIMS is not a preprocessing pipeline. It does not clean signals, estimate
    synchrony, or align clocks. It displays what you give it, which means it
    displays a misaligned signal faithfully as a misaligned signal. Bring
    measures that are already time-aligned; DIMS takes it from there.

---

This documentation is published at **<https://dims-network.github.io/dims/>** and updated with each software release. See [Citing DIMS](citing.md) for how to cite the publications and software.
