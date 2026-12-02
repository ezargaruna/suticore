# NITYA × .todeus passport editions

The passport now offers twelve written editorial editions and thirteen language
selections. The Yazekh selection shows an explicitly labeled English source.
Its source baseline is revision c20695d6780502f96390ce87e89b9a87babfcff4.

Coverage includes the page title and description, navigation, ten module roles
and their limits, six interaction steps, review labels and release descriptions.
There are 92 copy fields per written edition. The twelve original translated
phrase examples retain their exact source wording. The additional authorial
Yazekh seed retains its distinct status. The page remains a concept specification.

The English source was updated to describe the current public NITYA practice
and the language selector accurately. Descriptions of .todeus apply to a proposed
interaction. The linked language register and invitation kit have visible
English-language markers.

The [coverage record](../../locales/nitya-passport/coverage.json) records the
source revision, source hash, generated page hash, original-phrase hashes and
per-route review status. Independent linguistic and cultural review is pending.
Esperanto needs fluent-reader review, Sanskrit and Latin need specialist review.

## Verification on 25 November 2026

- The local Pages preparation command completed with the required checks
- All thirteen selections were exercised at a 320-pixel viewport, including
  visible copy, metadata, language direction, navigation and original examples
- The homepage link passed its language to the embedded passport, the frame
  title followed a language change, and keyboard anchors focused the local target
- English, Arabic and Sanskrit standalone editions had zero reported violations
  in the automated WCAG 2 A/AA and WCAG 2.1 A/AA rules checked
- Arabic night and contrast themes had zero reported violations in the checked
  automated rules
- The existing care-page keyboard skip link remained functional
- Both VereNium ZIP aliases matched byte for byte and passed CRC checks
- The ZIP contains the current passport and its NITYA practice destination,
  with the other original payloads preserved
- With network access disabled, the extracted Arabic passport opened the
  extracted NITYA practice in Arabic without JavaScript errors

These are scoped technical and editorial checks. Independent language review,
cultural review and manual assistive-technology assessment remain pending.
The release's public deployment is checked separately against actual page and
archive bytes and browser navigation.

## Embedded section links and release recovery · 2 December 2026

A direct custom-domain section URL preserved the selected language but lost
its target when the page opened inside the unified HTML dialog. The host now
passes a validated section ID to the document. After locale initialization,
the document focuses and scrolls to that section. The host grants only the
focus-without-user-activation iframe permission for a validated section URL;
it is reset when the frame is replaced. The existing sandbox is retained.
In-page keyboard links use
the same focus behavior and preserve naturally focusable targets.

The prior Pages run 45717438268 built and uploaded the artifact successfully,
but deployment immediately received an empty artifact metadata response.
The server-side cause is unknown; the logs do not establish a build defect.
A new full release is required because that run's one-day artifact has expired.
