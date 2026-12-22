# \[Artwork Title]

**Version:** 1.0  
**Date:** 22 December 2026  
**Course:** COMM2754  
**SDG 13 — Climate Action**

This project is an interactive 2D generative artwork developed using p5.js. It explores how excessive reliance on private fossil-fuel-powered vehicles contributes to greenhouse gas emissions. Through continuously generated traffic, geometric emission patterns, and procedural sound, the artwork visualizes how individual actions can accumulate into collective environmental consequences.

## 1\. Usage Notes

* Open the project webpage and scroll down from the information section to experience the artwork.
* Click anywhere within the artwork to add more vehicles. Each accepted click increases the target number of vehicles by a fixed amount.
* As traffic density increases, vehicles slow down, emissions accumulate, and the background gradually changes from blue to orange.
* When the traffic system becomes overloaded, additional clicks are temporarily disabled. Wait until congestion clears before interacting again.
* Stop clicking to allow traffic density and the visible emission intensity to gradually decrease.
* Observe how geometric subdivisions remain in previously affected areas. These persistent patterns represent environmental memory, while historical exposure influences the visual response to future emissions.
* Sound is generated through code and responds to traffic density, congestion, and emission intensity. Audio begins after user interaction and can be muted or unmuted using the audio control.
* Reload the webpage to generate a new composition and start a new session.

The artwork runs continuously and does not have a fixed ending. It is an artistic representation of environmental impact, not a scientifically calibrated emission model.

## 2\. Installation Instructions

### Requirements

* A modern web browser with JavaScript and audio support.
* The complete project files, including `index.html`, the JavaScript source files, and the stylesheet.
* A local web server for running the project offline or during development.

### Option A: Online

Visit the published project webpage

No installation is required when accessing the published webpage.

### Option B: Run Locally

1. Download the project repository or extract the project ZIP file.
2. Open the project folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Open `index.html` and select **Open with Live Server**.
5. Access the displayed local URL in your web browser.
6. Interact with the artwork to activate the sound.

Alternatively, run the following command from the project folder if Python 3 is installed:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your web browser.

Keep the original project folder structure and make sure that all required JavaScript libraries are available. An internet connection may be required if dependencies are loaded through a CDN.

## 3\. Documentation

The project uses the following technologies and development resources:

* [p5.js Official Website](https://p5js.org/)
* [p5.js Reference](https://p5js.org/reference/)
* [JavaScript Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* [Web Audio API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
* [United Nations — SDG 13: Climate Action](https://sdgs.un.org/goals/goal13)

The source code provides additional documentation on procedural road generation, vehicle movement, traffic congestion, particle systems, emission diffusion, color interpolation, environmental memory, geometric subdivision, and procedural audio.

The project's concept and visual direction are also documented in the accompanying design document, if provided.

## 4\. License

This project is distributed under the **GNU General Public License, version 3.0 (GPL-3.0)**.

The project may be used, modified, and redistributed under the terms of this license. Distributed modified versions must comply with the GPL-3.0 requirements.

See the accompanying LICENSE file for the complete license terms.

[GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html)

Third-party libraries remain subject to their respective licenses.

## 5\. Credits and Contact Information

**Artist and Developer:** Pham Nam Phuong - s4138481
**Group:** Thang Long Bam Sai Gon Bac
**Institution:** RMIT University Vietnam, Saigon South Campus, School of Communication and Design, Digital Media Program.

**Development:** p5.js, JavaScript, HTML, CSS, and procedural audio.

AI tools (ChatGPT and Codex) assisted with code development, debugging, and documentation. Visual and conceptual direction were developed by the artist in accordance with the group's shared style guide.

For questions, feedback, bug reports, or other enquiries:

* **Email:** s4138481@rmit.edu.vn

