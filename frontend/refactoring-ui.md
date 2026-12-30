# Notes from Refactoring UI book

## Table of contents

- [Notes from Refactoring UI book](#notes-from-refactoring-ui-book)
  - [Table of contents](#table-of-contents)
  - [Size isn’t everything](#size-isnt-everything)
  - [Don’t use grey text on colored backgrounds](#dont-use-grey-text-on-colored-backgrounds)
  - [Separate visual hierarchy from document hierarchy](#separate-visual-hierarchy-from-document-hierarchy)
  - [Balance weight and contrast](#balance-weight-and-contrast)
    - [Using contrast to compensate for weight](#using-contrast-to-compensate-for-weight)
    - [Using weight to compensate for contrast](#using-weight-to-compensate-for-contrast)
  - [Establish a spacing and sizing system](#establish-a-spacing-and-sizing-system)
  - [Relative sizing doesn’t scale](#relative-sizing-doesnt-scale)
  - [Establish a type scale](#establish-a-type-scale)
  - [Use good fonts](#use-good-fonts)
    - [Ignore typefaces with less than five weights](#ignore-typefaces-with-less-than-five-weights)
    - [Optimize for legibility](#optimize-for-legibility)
    - [Trust the wisdom of the crowd](#trust-the-wisdom-of-the-crowd)
    - [Steal from people who care](#steal-from-people-who-care)
    - [Developing your intuition](#developing-your-intuition)
  - [Keep your line length in check](#keep-your-line-length-in-check)
    - [Dealing with wider content](#dealing-with-wider-content)
  - [Baseline, not center](#baseline-not-center)
  - [Line-height is proportional](#line-height-is-proportional)
  - [Not every link needs a color](#not-every-link-needs-a-color)
  - [Use letter-spacing effectively](#use-letter-spacing-effectively)
  - [Improving all-caps legibility](#improving-all-caps-legibility)
  - [Ditch hex for HSL](#ditch-hex-for-hsl)

## Size isn’t everything

Instead of leaving all of the heavy lifting to font size alone, try using font weight or color to do the same job. Making a primary element bolder lets you use a more reasonable font size, and often does a better job at communicating its importance anyways.

Similarly, using a softer color for supporting text instead of a tiny font size makes it clear that the text is secondary while sacrificing less on readability.

## Don’t use grey text on colored backgrounds

Making text a lighter grey is a great way to de-emphasize it on white backgrounds, but it doesn’t look so great on colored backgrounds. That’s because the effect we’re actually seeing with grey on white is _reduced contrast_.

Making the text closer to the background color is what actually helps create hierarchy, not making it light grey. Hand-picking a color makes it easy to reduce the contrast without the text looking faded.

## Separate visual hierarchy from document hierarchy

It’s important to use semantic markup when building for the web, which means you’ll often be using heading tags like `h1`, `h2`, or `h3` a title to part of an interface.

Using an `h1` tag to add a title like _Manage Account_ to a page makes perfect sense semantically, but because we’re trained to believe that `h1` elements should be big, it’s easy to fall into the trap of making those titles bigger than they really need to be.

A lot of the time, section titles act more like _labels_ than headings — they are supportive content, they shouldn’t be stealing all the attention.

Usually the _content_ in that section should be the focus, not the title. That means that a lot of the time, titles should actually be pretty small.

## Balance weight and contrast

The reason bold text feels emphasized compared to regular text is that bold text covers more surface area — in the same amount of space, more pixels are used for text than for the background.

### Using contrast to compensate for weight

Reducing the contrast works like a counterbalance, making heavier elements feel lighter even though the weight hasn’t changed.

### Using weight to compensate for contrast

Just like how reducing contrast helps to de-emphasize heavy elements, increasing weight is a great way to add a bit of emphasis to low contrast elements.

This is useful when things like thin 1px borders are too subtle using a soft color, but darkening the color makes the design feel harsh and noisy. Making the border a bit heavier by increasing the width helps to emphasize it without losing the softer look.

## Establish a spacing and sizing system

If you want your system to make sizing decisions easy, make sure no two values in your scale are ever closer than about 25%.

A simple approach is to start with a sensible _base_ value, then build a scale using factors and multiples of that value.

16px is a great number to start with because it divides nicely, and also happens to be the default font size in every major web browser.

Once you’ve defined your spacing and sizing system, you’ll find that you’re able to design a hell of a lot faster, especially if you design in the browser (sticking to a system is easier when you’re typing in numbers than when you’re dragging with the mouse.)

Need to add some space under an element? Grab a value from your scale and try it out. Not quite enough? The next value is probably perfect.

While the workflow improvements are probably the biggest benefit, you’ll also start to notice a subtle consistency in your designs that wasn’t there before, and things will look just a little bit cleaner.

## Relative sizing doesn’t scale

It’s tempting to believe that every part of an interface should be sized relative to one another, and that if element A needs to shrink by 25% on smaller screens, that element B should shrink by 25%, too.

As a general rule, elements that are large on large screens need to shrink
_faster_ than elements that are already fairly small — the difference between
small elements and large elements should be less extreme at small screen
sizes.

Let go of the idea that everything needs to scale proportionately — giving yourself the freedom to fine-tune things independently makes it a hell of a lot easier to design for multiple contexts.

## Establish a type scale

Just like with spacing and sizing,a linear scale won’t work. Smaller jumps between font sizes are useful at the bottom of the scale, but you don’t want to waste time deciding between 46px and 48px for a large headline.

For interface design, a more practical approach is to simply pick values by hand.

When you’re building a type scale, don’t use `em` units to define your sizes. Because `em` units are relative to the current font size, the computed font size of nested elements is often not actually a value in your scale.

Stick to `px` or `rem` units — it’s the only way to guarantee you’re actually sticking to the system.

## Use good fonts

### Ignore typefaces with less than five weights

This isn’t _always_ true, but as a general rule, typefaces that come in a lot of different weights tend to be crafted with more care and attention to detail than typefaces with fewer weights.

Many font directories (like Google Fonts) will let you filter by “number of styles”, which is a combination of the available weights as well as the italic variations of those weights.

A great way to limit the number of options you have to choose from is to crank that up to 10+ (to account for italics). On Google Fonts specifically, that cuts out 85% of the available options, leaving you with less than 50 sans-serifs to choose from.

### Optimize for legibility

When someone designs a font family, they are usually designing it for a specific purpose. Fonts meant for headlines usually have tighter letter-spacing and shorter lowercase letters(_a shorter x-height_), while fonts meant for smaller sizes have wider letter-spacing and taller lowercase letters.

Keep this in mind and avoid using condensed typefaces with short x-heights for your main UI text.

### Trust the wisdom of the crowd

If a font is popular, it’s probably a good font. Most font directories will let you sort by popularity, so this can be a great way to limit your choices.

Leveraging the collective decision-making power of thousands of other people can make it a lot easier.

### Steal from people who care

Inspect some of your favorite sites and see what typefaces they are using.

There are a lot of great design teams out there full of people with _really_ strong opinions about typography, and they’ll often choose great fonts that you might have never found using some of the safer approaches outlined above.

### Developing your intuition

Once you start paying closer attention to the typography on well-designed sites, it’s not long before you feel pretty comfortable labeling a typeface as awesome or terrible.

You’re gonna be a type snob soon enough, but the advice outlined above will help get you by in the meantime.

## Keep your line length in check

For the best reading experience, make your paragraphs wide enough to fit between 45 and 75 characters per line. The easiest way to do this on the web is using _em_ units, which are relative to the current font size. A width of 20-35em will get you in the right ballpark.

### Dealing with wider content

If you’re mixing paragraph text with images or other large components, you should still limit the paragraph width even if the overall content area needs to be wider to accommodate the other elements.

It might seem counterintuitive at first to use different widths in the same content area, but the result almost always looks more polished.

## Baseline, not center

There are a lot of situations where it makes sense to use multiple font sizes to create hierarchy on a single line.

For example, maybe you’re designing a card that has a large title in the top left and a smaller list of actions in the top right. When you’re mixing font sizes like this, your instinct might be to vertically
center the text for balance.

A better approach is to align mixed font sizes by their _baseline_, which is the imaginary line that letters rest on. When you align mixed font sizes by their baseline, you’re taking advantage of
an alignment reference that your eyes already perceive.

## Line-height is proportional

You might have heard the advice that a line-height of about 1.5 is a good starting point from a readability perspective. While that’s not necessarily untrue, choosing the right line-height for your text is a bit more complicated than just using the same value across the board in all situations.

The reason we add space between lines of text is to make it easy for the reader to find the next line when the text wraps. Have you ever accidentally read the same line of text twice, or accidentally skipped a line? The line-height was probably too short.

The line-height and paragraph width should be proportional — narrow content can use a shorter line-height like 1.5, but wide content might need a line-height as tall as 2.

Line length isn’t the only factor in choosing the right line-height — font size has a big impact as well. For large headline text you might not need any extra line spacing, and a line-height of 1 is perfectly fine.

Line-height and font size are _inversely_ proportional — use a taller line-height for small text and a shorter line-height for large text.

## Not every link needs a color

Some links might not even need to be emphasized by default at all. If you’ve got links in your interface that are really ancillary and not part of the main path a user takes through the application, consider adding an underline or changing the color _only_ on hover.

## Use letter-spacing effectively

When styling text, a lot of effort is put into getting the weight, color, and line-height just right, but it’s easy to forget that letter-spacing can be tweaked, too.

As a general rule, you should trust the typeface designer and leave letter-spacing alone. That said, there are a couple of common situations where adjusting it can improve your designs.

When someone designs a font family, they design it with a purpose in mind. A family like Open Sans is designed to be highly legible even at small sizes, so the built-in letter-spacing is a lot wider than a family like Oswald which is designed for headlines.

If you want to use a family with wider letter-spacing for headlines or titles, it can often make sense to decrease the letter-spacing to mimic the condensed look of a purpose-built headline family.

Avoid trying to make this work the other way around though — headline fonts rarely work well at small sizes even if you increase the letter spacing.

## Improving all-caps legibility

The letter-spacing in most font families is optimized for normal “sentence case” text — a capital letter followed by mostly lowercase letters.

Lowercase letters have a lot of variety visually. Letters like _n_,_v_, and _e_ fit entirely within a typeface’s x-height, other letters like _y_, _g_, and _p_ have descenders that poke out below the baseline, and letters like _b_, _f_, and _t_ have ascenders that extend above.

All-caps text on the other hand isn’t so diverse. Since every letter is the same height, using the default letter-spacing often leads to text that is harder to read because there are fewer distinguishing characteristics between letters.

For that reason, it often makes sense to increase the letter-spacing of all-caps text to improve readability:

## Ditch hex for HSL

Hex and RGB are the most common formats for representing color on the web, but they’re not the most useful. Using hex or RGB, colors that have a lot in common visually look nothing alike in code.

HSL fixes this by representing colors using attributes the human-eye intuitively perceives: _hue_, _saturation_, and _lightness_.

**Hue** is a color’s position on the color wheel — it’s the attribute of a color that lets us identify two colors as “blue” even if they aren’t identical. Hue is measured in degrees, where 0° is red, 120° is green, and 240° is blue.

**Saturation** is how colorful or vivid a color looks. 0% saturation is grey (no color), and 100% saturation is vibrant and intense. Without saturation, hue is irrelevant — rotating the hue when saturation is 0% doesn’t actually change the color at all.

**Lightness** is just what it sounds like — it measures how close a color is to black or to white. 0% lightness is pure black, 100% lightness is pure white, and 50% lightness is a pure color at the given hue.
