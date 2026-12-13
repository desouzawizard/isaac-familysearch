<!-- Part of the familysearch-catalog-and-images skill (Catalog → film → page → attach). Moved verbatim from SKILL.md. -->

## 4. Reading the page — DeepZoom tiles

```js
window.__setB = ap => window.__B='https://sg30p0.familysearch.org/service/records/storage/deepzoomcloud/dz/v1/apid:'+ap+'/image_files/';
window.__probe=(L,c,r)=>new Promise(res=>{const i=new Image();i.onload=()=>res(1);i.onerror=()=>res(0);i.src=window.__B+L+'/'+c+'_'+r+'.jpg';});
window.__stackF=(L,c0,c1,r0,r1,sc,f)=>{document.getElementById('__ov')?.remove(); const ov=document.createElement('div'); ov.id='__ov';
  ov.style.cssText='position:fixed;inset:0;background:#fff;z-index:2147483647;overflow:hidden'; document.body.appendChild(ov);
  for(let c=c0;c<=c1;c++)for(let r=r0;r<=r1;r++){const im=document.createElement('img'); im.src=window.__B+L+'/'+c+'_'+r+'.jpg';
  im.style.cssText=`position:absolute;left:${(c-c0)*256*sc}px;top:${(r-r0)*256*sc}px;width:${256*sc}px;filter:${f||''}`; ov.appendChild(im);} };
// ⛔ wait for every tile before the screenshot — otherwise half the page is white
window.__ready = async () => { const imgs=[...document.querySelectorAll('#__ov img')];
  await Promise.all(imgs.map(i=>i.complete?1:new Promise(r=>{i.onload=r;i.onerror=r;})));
  return imgs.filter(i=>i.naturalWidth>0).length+'/'+imgs.length; };
```

- ⛔ The tile path must be `apid:<APID>`; the `<ark>` form returns nothing. Load as `<img>` from the
  `sg30p0` host (fetch to that host is CORS-blocked), **or** `fetch` the same path on
  `www.familysearch.org` (`/service/records/storage/deepzoomcloud/dz/v1/apid:<APID>/…`) with the
  bearer header. Fetched tiles can be drawn into one `<canvas>` with `createImageBitmap`, which lets
  you crop to an exact pixel region and wait on a single promise.
- **Get the max level from the descriptor, no probing:** `…/apid:<APID>/image.xml` returns
  `<Size Width Height>`; max level = ceil(log2(longer side)) (12, 13 or 14 — it varies within one
  film). Level L pixel coordinates = full-size coordinates ÷ 2^(max−L).
- **Measure the viewport every session** (`window.innerWidth` against the screenshot width). It has
  been 2560→1568 (×0.61) and 2174→1456 (×0.67) on the same machine. Overview at L11 (scale
  ~1.2) to find the entries; read at max level, scale 0.8–1.25. `grayscale(1) contrast(1.3–1.4)`.
- Call `__stackF` → `__ready()` → screenshot, every time.
- Remove the overlay (`#__ov`) before using the page again.
