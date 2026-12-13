Title: How Was This Made? The 2026 Holiday Card
Date: 2026-12-01 10:00:00 MST
Category: Projects
Tags: holiday, card, pen plotter, linedream, plotplanner
Slug: holiday-card
Authors: Marc Leonard
Summary: A quick tour of this year's holiday card: drawn in code, plotted with real pens, then cut and sent out by hand.

Thanks for scanning the card! Here's the quick version of how it came together.

<figure>
<img src="/img/blog/holiday-card/plotter-closeup.jpg" alt="Close-up of the pen plotter's head drawing our house in black ink on a sheet of four cards.">
</figure>

## By the numbers

- **18 sheets**, four cards each, for **72 cards**
- **8,926 paths per sheet**, or about **160,000** in total. A path is one pen-down stroke.
- **About 2¼ hours per sheet**, or roughly **40 hours** of plotting
- **3 colors** of ink, and only **about 2 pens** used up along the way

## What's a pen plotter?

A pen plotter is a robot that draws with a real pen. Two motors move the pen around the page on an X and Y axis, and a small servo lifts it up and puts it down. You give it a vector drawing (an SVG), and it traces every line, one stroke at a time. Nothing on the front of your card is printed: every line is actual ink.

## The software

Both pieces are things I wrote. [LineDream](https://linedream.marcrleonard.com) is a Python library for making line drawings as SVGs, and the card's artwork came out of it. [PlotPlanner](https://github.com/marcrleonard/PlotPlanner) takes that SVG, lays it out on the page, orders the paths so the pen isn't zig-zagging around, and drives the plotter.

<figure>
<img src="/img/blog/holiday-card/plot-planner.jpg" alt="PlotPlanner in the browser, showing the card drawing, a finished 6,095-path plot, and the plotter speed and pen settings." loading="lazy">
<figcaption>An early single-card test: 6,095 paths and about an hour and twenty minutes of plotting.</figcaption>
</figure>

## One pen per color

A plotter only holds one pen at a time, so each color is its own layer in the SVG: black for the drawing, red for "Merry Christmas" and the lights, and green for the garland. PlotPlanner draws one layer, then pauses so I can swap in the next pen, and carries on from there.

## Prototyping (with whiskey)

Some people pour a drink and watch the fire. I poured a drink and watched a robot beep-boop its way across test cards, tweaking the speed, pen height and placement between runs until the plots came out clean and fast.

<figure>
<img src="/img/blog/holiday-card/prototype.jpg" alt="The pen plotter drawing a test card on the kitchen counter, next to a cocktail shaker and two glasses of whiskey." loading="lazy">
</figure>

## Printing them for real

For the real run, the plotter drew four cards on each big sheet, with the "how was this made?" QR code on the back panel.

<figure>
<video controls playsinline preload="metadata" poster="/img/blog/holiday-card/plotting-poster.jpg">
<source src="/img/blog/holiday-card/plotting.mp4" type="video/mp4">
</video>
<figcaption>The plotter working through a sheet of four cards.</figcaption>
</figure>

## Cutting, folding, delivering

Then came the analog part: a paper trimmer and a rotary cutter to split each sheet into cards, a fold down the middle, and into envelopes.

<figure>
<img src="/img/blog/holiday-card/cutting.jpg" alt="Plotted sheets of four cards on the dining table next to a cutting mat, rotary cutter and paper trimmer." loading="lazy">
</figure>

<figure>
<img src="/img/blog/holiday-card/finished.jpg" alt="The finished card: a black ink drawing of our house in front of the mountains, with Merry Christmas in red and a green holly garland." loading="lazy">
</figure>

The quality-control team signed off.

<figure>
<img src="/img/blog/holiday-card/kids.jpg" alt="Two kids giving a thumbs up next to a finished card on the table." loading="lazy">
</figure>

Happy holidays from all of us!
