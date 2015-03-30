This last week has been a slow one, & I've only really worked on one feature (besides the refactoring) - the alternative animation style I talked about a little bit in the last post.

The animation method is best described as a 'flying wing' - basically a small section of the total flight is drawn, & this section moves along the path of the flight, with the flight disappearing behind it.

Now, this took a while to get my head around - & it's still kind of buggy. This animation code is in all of the different parts which make up a flight - the flight, manoeuvres & components. In the components, a method for scaling the back of components needed to be written, then in the manoeuvres there needed to be a method for going through from the beginning to the end & in the flight, there needed to be support for having part of the wing in two manoeuvre when the wing is between the two. The simplest parts to write were the components & flight flying wing bits, but the manoeuvres section was tricky due to components being different lengths & the animation function taking a value between 0 & 1 (the only logical way to implement it).

In pseudocode:
progress *= getLength();

       for (i = 0; i < components.length
          && componentsCumulativeLength[i] < progress; i++) {
          components[i].animate(0f, AnimationStyle.TWO);
       }

       float cLength = Math.abs(components[i].getLength()),
          cProgress = (cLength - (componentsCumulativeLength[i] - progress)) / cLength;

       // wing will fit in this component
       if (componentsCumulativeLength[i] - progress > AnimationManager.WING_LENGTH) {

          // start & end of wing
          components[i].animate(cProgress,
             cProgress + (AnimationManager.WING_LENGTH / cLength), AnimationStyle.TWO);
          i++;

       } else {

          // start of wing
          components[i].animate(cProgress, 1f, AnimationStyle.TWO);

          float wingLeft = AnimationManager.WING_LENGTH - (cProgress * cLength);

          // scaling component across back
          for (i++; i < components.length
             && wingLeft - components[i].getLength() > 0; i++) {

             wingLeft -= components[i].getLength();
             components[i].animate(1f, AnimationStyle.TWO);
          }

          if (i < components.length) {

             // end of wing
             float mid = 1f - ((componentsCumulativeLength[i]
                - AnimationManager.WING_LENGTH - progress)
                / Math.abs(components[i].getLength()));


             // TODO: fix this flippin' piece
             // if we go off the end of the cumulative lengths, we get nasty negative scaling
             if (mid >= 0 && mid <= 1) {

                // scaling component across front
                components[i].animate(mid, AnimationStyle.TWO);
                i++;
             }
          }

       }

       if (i < components.length) {
          for (; i < components.length; i++) {
             components[i].animate(0f, AnimationStyle.TWO);
          }
       }