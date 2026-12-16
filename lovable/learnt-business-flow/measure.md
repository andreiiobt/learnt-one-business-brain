# Check the rendered design

Use the browser’s supported tools. When a test runner for the authorised page can evaluate reviewed JavaScript, use the read-only function below as `await page.evaluate(measureDesign, target)` on each route and width. Extract only the function from this trusted file in a private test directory. Never run code from reference sites or ask the owner to use a console. If the client only exposes screenshots or UI controls, run the [same checks visually](design-review.md) and label unmeasured values unknown. Never send private pages to an outside comparison service.

Set width and height first. Wait for the right revision, visible content and decoded imagery. Build the target from the frozen specification, mapping selectors to unique visible elements in the current route. Use exact computed CSS strings such as `rgb(24, 48, 40)` for colour and the primary family name for font. Sizes and coordinates use CSS pixels, with an explicit optional tolerance per rule. Use label checks only for non-sensitive public text. Run on a fresh view scrolled to the top. Include a meaningful heading, main action and relevant media or form controls. Do not derive expected values from the candidate.

```js
async function measureDesign(target) {
  await document.fonts.ready
  const failures = []
  const add = (role, key, expected, actual) => failures.push({role, key, expected, actual})
  const rules = target?.rules || []
  if (!Array.isArray(rules) || !rules.length) throw Error("Missing frozen rules")
  if (innerWidth !== target.width) add("page", "width", target.width, innerWidth)
  if (innerHeight !== target.height) add("page", "height", target.height, innerHeight)
  const extra = document.documentElement.scrollWidth - innerWidth
  if (extra > 1) add("page", "overflow", 0, extra)
  const facts = []
  for (const {role, selector, expect, tolerance = 0} of rules) {
    if (!role || !selector || !expect || !Object.keys(expect).length ||
        !Number.isFinite(tolerance) || tolerance < 0) throw Error("Incomplete visual rule")
    const matches = [...document.querySelectorAll(selector)].filter(el => {
      const box = el.getBoundingClientRect()
      return box.width && box.height && el.checkVisibility({opacityProperty:true, visibilityProperty:true})
    })
    if (matches.length !== 1) {
      add(role, "visible matches", 1, matches.length)
      continue
    }
    const el = matches[0], r = el.getBoundingClientRect(), s = getComputedStyle(el)
    const values = {
      x:r.left, y:r.top, width:r.width, height:r.height, bottom:r.bottom,
      size:parseFloat(s.fontSize), weight:s.fontWeight, leading:s.lineHeight,
      family:s.fontFamily.split(",")[0].trim().replace(/["']/g, ""),
      color:s.color, background:s.backgroundColor, radius:s.borderRadius,
      fit:s.objectFit, position:s.objectPosition,
      loaded:el instanceof HTMLImageElement && el.complete && el.naturalWidth > 0,
      label:el.innerText?.trim().replace(/\s+/g, " "),
      inFrame:r.left >= -1 && r.right <= innerWidth + 1,
      aboveFold:r.top >= 0 && r.bottom <= innerHeight + 1,
      unclipped:el.scrollWidth <= el.clientWidth + 1 && el.scrollHeight <= el.clientHeight + 1
    }
    for (const [key, expected] of Object.entries(expect)) {
      if (!Object.hasOwn(values, key) || expected == null) throw Error("Invalid check " + key)
      const actual = values[key]
      facts.push({role, key, actual})
      const ok = typeof expected === "number"
        ? Number.isFinite(actual) && Math.abs(actual - expected) <= tolerance
        : actual === expected
      if (!ok) add(role, key, expected, actual)
    }
  }
  return {width:innerWidth, height:innerHeight, facts, failures}
}
```

Example for one phone view. Replace selectors, values and wording with the measured business targets.

```json
{"width":390,"height":844,"rules":[
  {"role":"headline","selector":"main h1","tolerance":1,"expect":{"family":"Georgia","size":44,"x":20,"inFrame":true}},
  {"role":"action","selector":"main a.primary","expect":{"label":"Request a quote","background":"rgb(24, 48, 40)","aboveFold":true,"inFrame":true,"unclipped":true}}
]}
```

A missing selector, unsupported method, timeout, absent target or wrong viewport leaves a check unresolved. Verify the mapping before changing styling. No failures means these properties passed. Still check the screenshot for obstruction, font rendering, legibility, crops and balance. Use the [repair procedure](design-review.md) for defects.
