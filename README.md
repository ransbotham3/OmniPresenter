<p align="center">
  <img src="iconOmniPresenter.svg" alt="OmniPresenter" width="120"/>
</p>

<h1 align="center">OmniPresenter</h1>

<p align="center">
  <strong>One presenter view for PDF, PowerPoint, and Keynote decks.</strong><br>
  <em>Run a single talk or a whole session of speakers from one window, on one clock.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-supported-success" alt="macOS"/>
  <img src="https://img.shields.io/badge/Windows-supported-success" alt="Windows"/>
  <img src="https://img.shields.io/github/v/release/ransbotham3/OmniPresenter?sort=semver&color=orange&label=release" alt="Latest release"/>
</p>

<p align="center">
  <em>Developed by the <a href="https://www.bc.edu/bc-web/schools/carroll-school/sites/center-for-the-economics-of-ideas.html">Center for the Economics of Ideas</a><sup><a href="#about-the-center">†</a></sup> at the Boston College Carroll School of Management.</em>
</p>

<p align="center">
  <img src="OmniPresenter_Present.png" alt="OmniPresenter presenter view with current and next slide, timer, and slide strip" width="820"/>
</p>

---

<a id="download"></a>

## Download the latest release

### OmniPresenter

Mac: https://github.com/ransbotham3/OmniPresenter/releases/latest/download/OmniPresenter.dmg

Windows: https://github.com/ransbotham3/OmniPresenter/releases/download/setup/OmniPresenterSetup.exe

---

## Contents

- [Why OmniPresenter exists](#why-omnipresenter-exists)
    - [For a single presenter](#for-a-single-presenter)
    - [For a session with several presenters](#for-a-session-with-several-presenters)
- [Getting Started](#getting-started)
    - [Install](#install)
    - [First five minutes](#first-five-minutes)
- [Key features](#key-features)
    - [Tour: what's inside](#tour-whats-inside)
    - [File formats](#file-formats)
- [Feedback](#feedback)
- [Full feature list](#full-feature-list)

## Why OmniPresenter exists

### For a single presenter

Each presentation program has its own presenter view, and each works only with its own files.

- **PDF decks** (from LaTeX Beamer, or exported from anything else) usually open in PDF viewers built for reading, not presenting.
- **PowerPoint and Keynote** show only their own files, and only where they are installed. Keynote does not run on Windows.

OmniPresenter reads PDF, PowerPoint, and Keynote files itself and presents them all the same way: current slide, next step, notes, and a talk timer. PowerPoint and Keynote do not need to be installed, and Keynote files open on Windows too. The same pointers, ink, slide grid, and search work for every format, and Review checks the deck before the talk.

### For a session with several presenters

- **Session chairs** keep the schedule on paper, track each speaker's time by hand, and swap laptops or reopen files between talks.
- **Mixed formats** mean a session needs PowerPoint, Keynote, and a PDF viewer, and a switch between them for each speaker.

In OmniPresenter, a *program* lists the session's speakers, each with a deck and a time slot. The chair's slides, the speakers' decks, and the timer all stay in one window, and the audience screen moves from one speaker's last slide straight to the next speaker's first. Speakers whose decks haven't arrived yet keep their place in the schedule, and the schedule saves as a PDF.

## Getting Started

### Install

*(Binaries are signed, and the Mac app is notarized.)*

#### macOS

1. [Download the `.dmg`](https://github.com/ransbotham3/OmniPresenter/releases/latest/download/OmniPresenter.dmg) and open it.
2. Drag **OmniPresenter** into your `Applications` folder.
3. Double-click **OmniPresenter** to launch.

#### Windows

1. [Download `OmniPresenterSetup.exe`](https://github.com/ransbotham3/OmniPresenter/releases/download/setup/OmniPresenterSetup.exe).
2. Double-click to run.

### First five minutes

1. Open a deck: a `.pdf`, `.pptx`, or `.key` file.
2. Connect a second screen or projector. The audience sees the slide; you see the presenter view.
3. Step through with the arrow keys. The presenter view shows the current slide, the next step, your notes, and the timer.
4. Try **Slide Grid** to jump anywhere, or **Find** to search the deck's text.
5. For a session with several speakers, choose **New Program**, add each speaker's deck under **Plan**, and set their times.

## Key features

### Tour: what's inside

#### Present

Current slide, next step, notes, and a timer that turns amber near the end of the talk. The strip at the bottom runs across every speaker in the program:

<p align="center">
  <img src="OmniPresenter_Present.png" alt="Presenter view with current and next slide, timer, and slide strip" width="820"/>
</p>

Notes come from wherever the deck keeps them: Beamer notes pages, pdfpc notes (shown as Markdown), or PowerPoint and Keynote speaker notes.

**Laser pointer, spotlight, and magnifier.** You point on your own screen; the audience sees this:

<table>
  <tr>
    <th align="center">Laser pointer</th>
    <th align="center">Spotlight</th>
    <th align="center">Magnifier</th>
  </tr>
  <tr>
    <td><img src="OmniPresenter_Laser.png" alt="Audience view with a red laser dot on a confusion matrix cell"/></td>
    <td><img src="OmniPresenter_Spotlight.png" alt="Audience view darkened except for a circle around a photo"/></td>
    <td><img src="OmniPresenter_Magnifier.png" alt="Audience view with a round lens enlarging part of a photo"/></td>
  </tr>
</table>

**Pen, highlighter, straight line, arrow, and eraser, in several colors and widths.** Ink stays on the slide until you clear it, and you can save a copy of the deck with the ink:

<p align="center">
  <img src="OmniPresenter_Ink.png" alt="Audience view of a slide with a red pen circle, a yellow highlight, a blue straight line, a green arrow, and a fine black underline" width="820"/>
</p>

#### Plan

Build a session: chair slides, speakers, their decks and time slots. The schedule updates as you move speakers, skip one, or add a speaker whose deck hasn't arrived yet. Save the schedule as a PDF to hand out:

<p align="center">
  <img src="OmniPresenter_Plan.png" alt="Plan view of the Thursday morning session of the NBER Summer Institute 2026 Digital Economics and AI meeting: introductions, four talks, a break, and lunch, with start and end times" width="820"/>
</p>

#### Slide Grid

Every slide at once, grouped by speaker when a program has several. Click one to go there:

<p align="center">
  <img src="OmniPresenter_SlideGrid.png" alt="Slide grid showing every slide of a deck" width="820"/>
</p>

#### Review

Check a deck before the talk. Review looks for problems in 36 categories, from fonts, contrast, and image resolution to leftover template text, links, and accessibility:

<p align="center">
  <img src="OmniPresenter_Review.png" alt="Review view: two slides, each with four findings, beside the proposed fix; the selected finding has an arrow to the text it refers to" width="820"/>
</p>

### File formats

| Format     | Extensions                 |
| ---------- | -------------------------- |
| PDF        | `.pdf`                     |
| PowerPoint | `.pptx`, `.ppsx`, `.pptm`  |
| Keynote    | `.key`                     |
| Program    | `.opp` (an OmniPresenter session) |

## Feedback

### For presenters and session chairs

If you present from PDF, PowerPoint, or Keynote, or run sessions with several speakers, grab the [current release](#download) at the top of this page. Let us know you are using it. We'd love to hear about your experiences.

### Issues and bugs

If a deck doesn't look right, a feature is missing, or something breaks, [open an issue](https://github.com/ransbotham3/OmniPresenter/issues). Attaching the deck (or a small example that shows the problem) helps. Feedback shapes the next release.

---

## Full feature list

<details>
<summary><strong>Click to expand</strong></summary>

### Decks

- Opens PDF, PowerPoint (`.pptx`, `.ppsx`, `.pptm`), and Keynote (`.key`) files, on Mac and Windows, without PowerPoint or Keynote installed.
- Shows each overlay or build as its own step.
- Plays slide transitions, including Beamer transitions on single overlay steps.
- Auto-advances slides that set a duration.
- Plays video and audio on slides, with pause and stop.
- Outline of the deck's sections; Beamer backup slides after the end of the talk are marked as backup.

### Presenter view

- Current slide, next step, and notes, with notes on the right, left, top, or bottom, or hidden.
- Notes from Beamer notes pages, pdfpc notes (Markdown), and PowerPoint and Keynote speaker notes.
- Slide strip and slide grid for jumping to any slide.
- Find, Find Next, and Find Previous over the deck's text, without changing what the audience sees.
- Black screen, white screen, and freeze audience screen.
- Swap screens; separate audience window for sharing in a video call.

### Pointers and ink

- Laser pointer, spotlight, and magnifier.
- Pen, highlighter, straight line, arrow, and eraser, in several colors and widths.
- Undo, redo, hide ink, clear ink on a slide or on all slides.
- Save a copy of the deck with ink.

### Timing

- Talk clock with a warning before the end, set per talk or read from the pdfpc package.
- Elapsed time, slide, and step progress bars.

### Programs (sessions with several speakers)

- Chair slides and speaker decks in one program, on one clock.
- Start times, lengths, and fixed end times per speaker.
- Move speakers earlier or later, skip a speaker, replace a deck, or add a speaker without a deck yet.
- Next Speaker and Previous Speaker while presenting.
- Save the schedule as a PDF.

### Review

- Checks a deck in 36 categories, including typography, images, color and contrast, charts, tables, citations, links and QR codes, speaker notes, accessibility, privacy and metadata, and format-specific checks for PowerPoint, Keynote, and Beamer.
- Settings choose which checks run and their thresholds.

</details>

<details>
<summary><strong>Roadmap notes</strong></summary>

After the project settles, the source code will be made openly available.

</details>

---

<a id="about-the-center"></a>

<sub><strong>† About the Center for the Economics of Ideas.</strong> The Center for the Economics of Ideas is a research center at Boston College's Carroll School of Management, launched in 2023. Its founding director is Paul Romer, the Seidner University Professor and 2018 Nobel laureate in economics recognized for demonstrating how economic forces govern firms' willingness to produce new ideas and innovations; at BC, Romer teaches "Digital Self Defense With Python" and focuses on digital security, authenticity, and integrity. He is joined by Sam Ransbotham, Professor of Business Analytics and the Mastrocola Dean's Faculty Fellow, whose work centers on machine learning and AI in business. The Center's three focus areas (communicating ideas, digital authenticity, and the promotion of open collaboration) together aim to develop tools that combine prose with code, certify the integrity of digital files for authors and publishers, and safeguard the economics of ideas in the digital age.</sub>
