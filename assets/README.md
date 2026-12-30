# Assets

Brand artwork for marketplace listings and this repository's README.

| File | What it is | Used by |
| --- | --- | --- |
| Logo | The square Pics.io app mark, PNG, 192×192. | The Codex, Cursor and portable manifests, and the README header. The Claude directory reads its own copy, the icon beside the Claude plugin manifest. |

The validate action checks that every logo and icon path in a manifest resolves,
so add the file before you reference it.

## Replacing them

The logo came from a public Pics.io surface, not from the brand kit. A square
mark exported at **512×512** would be a straight upgrade — plugin cards render
anywhere from 32 px to about 128 px, and a native 512 export stays crisp on a
retina display where the current 192 px source has to be upscaled. Drop the
replacement in under the same name, in both places.

Keep the mark legible at 32×32 and leave a little padding inside the canvas so
it doesn't collide with the card edge.
