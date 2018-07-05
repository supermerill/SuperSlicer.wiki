Guide to wrinting c++:


BAD:

```offsets = this->config->thin_walls ?`
    `// This path will ensure, that the perimeters do not overfill, as in `
    `// prusa3d/Slic3r GH #32, but with the cost of rounding the perimeters`
    `// excessively, creating gaps, which then need to be filled in by the not very `
    `// reliable gap fill algorithm.`
    `// Also the offset2(perimeter, -x, x) may sometimes lead to a perimeter, which is larger than`
    `// the original.`
    `offset2_ex(last,`
        `-(distance + min_spacing/2 - 1),`
            `min_spacing / 2 - 1) :`
    `// If "detect thin walls" is not enabled, this paths will be entered, which `
    `// leads to overflows, as in prusa3d/Slic3r GH #32`
    `offset_ex(last, - distance);```
