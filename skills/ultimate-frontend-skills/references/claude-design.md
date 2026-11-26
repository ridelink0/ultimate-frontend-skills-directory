# Claude Design with Ultimate Frontend Skills

When the person supplies a Claude Design project or handoff, implement that
design and keep it intact: typography, spacing, composition and palette come
from the design, not from the house style. The house style applies only when
there is no supplied design.

Access to Claude Design is the person's own: they open claude.ai/design and
sign in themselves. Claude never signs in, consents, enrols or handles any
credential for them, and never reports a remote Design operation as done
without its actual result.

## Implementing a supplied design

1. Read every artboard at the widths it was drawn at, and build at those widths.
2. Keep the design's type, spacing scale, colours and layout exactly; where a
   value is ambiguous, measure it from the artboard rather than guess.
3. Add only what the design leaves open: responsive behaviour between
   artboard widths, focus states, reduced-motion variants.
4. Compare the built page with the artboards side by side and fix every
   difference before calling it done.

## If no design is supplied

Use the house style in SKILL.md and the section library.
