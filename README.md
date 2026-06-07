# 👾 micro:pet friend

A zero-dependency, high-aesthetic retro pixel-art themed website and portal for the **micro:pet friend** workshop. In this 4-week cohort, students ages 8–14 learn core visual block coding (variables, loops, logic, sensor inputs) by building their own custom virtual pet (Tamagotchi) on a BBC micro:bit board, complete with physical cardboard houses and wearable straps.

## 📁 Repository Structure

The project is structured to run entirely inside a web browser without any local Node.js or npm dependencies:

*   **`index.html`** - The public landing page. Features workshop specs (ages, size, duration) and a custom CSS-styled **Virtual micro:bit Tamagotchi Simulator** with Button A (feed), Button B (play), and Shake events that decay over time.
*   **`curriculum.html`** - The student manual and educator handbook. Contains step-by-step guides for Weeks 1 to 4, visual MakeCode block representations styled in CSS, paired WebUSB flashing methods, hex code templates, and diagnostic guides.
*   **`signup.html`** - The registration portal. Computes tuition and core hardware kit selection fees in real-time. Automatically converts prices into local currencies (SGD, THB, USD) matching saved dashboard configurations.
*   **`internal.html`** - The private administrative operations dashboard. Features location preset models (Chiang Mai, Singapore, Seattle), staffing TA rate inputs, an SVG break-even chart, a scenario feasibility matrix, promotional copywriting assets, and a downloadable `.ics` calendar scheduler.
*   **`style.css`** - Shared style sheets. Tailored with a vibrant pixel-art gaming aesthetic using Google Fonts, grid layouts, glassmorphic cards, and scanline CRT overlays.

## 🚀 Getting Started (Local Development)

Since this project has **zero external dependencies**, you do not need to run `npm install`. You can preview the entire site locally using any standard web server.

### Option A: Using Python (Recommended)

1. Open your terminal.
2. Navigate to the project folder:
   ```bash
   cd /Users/DRC/Antigravity/projects/microbit-pet-workshop/
   ```
3. Run the built-in HTTP server:
   ```bash
   python -m http.server 8000
   ```
4. Open your browser and navigate to:
   ```
   http://localhost:8000
   ```

### Option B: Double-click HTML

You can also double-click `index.html` to open it in your browser directly as a file path (e.g. `file:///...`), although some local storage sync behaviors might vary based on browser security policies.
