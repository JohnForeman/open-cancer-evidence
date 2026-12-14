# Synthetic stress test: when a correction can hide a true change

**Status:** Executed and rerun. Deterministic geometry only; no CT images, scanner-specific physics, patient data, or clinical inference. Not an independent external replication.

## Question and method

Can a fixed sphere-derived correction suppress false growth flags when voxel spacing changes without also hiding prescribed volume changes in unseen shapes? We fit one multiplicative correction per slice spacing on three sphere sizes, then froze both corrections. The held-out tests use a flat ellipsoid, its equal-volume rotation, a tall ellipsoid, and a different sphere. Compare raw and corrected volume ratios for unchanged objects and exact +25% changes over six deterministic pairs of voxel-grid offsets. The arbitrary +20% flag is a test rule, not a clinical threshold. Offsets are not independent specimens.

## Results for 3 mm → 1 mm, flat ellipsoid

| Occupancy threshold / subcells per axis | False flags on unchanged, raw → corrected | Flags on true +25%, raw → corrected |
| --- | --- | --- |
| 50% / 9 | 2/6 → 0/6 | 4/6 → 3/6 |
| 50% / 5 | 2/6 → 1/6 | 4/6 → 3/6 |
| 60% / 9 | 2/6 → 0/6 | 6/6 → 6/6 |

At 60% occupancy, the rotated shape lost one known-change flag (6/6 → 5/6). Using the same spacing for both measurements cancels the multiplicative correction. The counterexample shows why a comparison needs both unchanged and known-change controls. It does not estimate real error rates or establish that such corrections generally fail.

## Prior art and next test

[Avila et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC10498266/) used a physical reference to estimate scanner response and compared simulated performance with repeat phantom CT scans. [Gavrielides et al.](https://pubmed.ncbi.nlm.nih.gov/24119348/) studied minimum detectable volume change. Neither phantom simulation nor measuring minimum detectable change is presented here as a new idea.

Start with the [PHANTOM-FDA version 2 metadata digest](https://www.cancerimagingarchive.net/wp-content/uploads/PhantomFDA_MetaData_v2.csv), not the older digest or the full scan download. Retrieved on 2026-12-14: 882,578 bytes, 4,433 rows and 4,433 unique Series UIDs; 480 rows are labeled `NoduleLayout_1` and 720 `NoduleLayout_4`. SHA-256: `28dd3ad7677723dda62e98b5bb44c35d24c0549f2facb36ed5bdf19800b286f6`. The digest has Study Date and Study Description but no Study UID or documented exposure-pair identifier. For example, ten Layout 1 series share the June 19, 2007 date and the same Philips exposure, pitch, collimation, slice thickness, increment and kernel labels. Matching metadata or matching row counts do not identify which reconstructions belong to the same exposure.

Use the [archive's layout descriptions and Table 3](https://www.cancerimagingarchive.net/collection/phantom-fda/) to cross-check object identity. The archive describes the reference volume estimates as based on measured mass and supplied density; the approximate center coordinates come from CT. Confirm both separately for each object. As a negative control, the two different irregular +30 HU objects in Layout 2 labeled 12 and 15 mm have listed volumes of 676 and 263 µL, respectively. Do not join by nominal diameter or cube its ratio to derive a reference volume.

**Metadata-only contribution:** Build a small candidate manifest starting with Layout 1 spheres, then a separately verified nonspherical object. Record scanner and settings, layout and object identity evidence, study and series UIDs where available, reference-volume and centroid sources, and estimated download size. Distinguish reconstructions of the same exposure from repeat exposures and mark unverifiable pairs unmatched; never infer pairs from row order. No real scan pairing, scan download, or measurements have been performed here.

## Reproduce

Save the block as `phantom-correction-stress.js` and run `node phantom-correction-stress.js`. No dependencies. Output records raw then corrected statistics; `above20` is the flag count.

```js
function run(n,threshold) {
const ref=a=>4*Math.PI/3*a.reduce((p,v)=>p*v,1);
const avg=a=>a.reduce((s,v)=>s+v,0)/a.length;
const phases=[[.12,.19,.07],[.36,.73,.21],[.81,.32,.43],[.55,.84,.68],[.91,.54,.89],[.27,.06,.56]];
const proto=[1,3], xy=.8;
function meas(a,dz,p) {
 const step=[xy,xy,dz], bounds=a.map((v,i)=>Math.ceil(v/step[i])+2);
 const axis=(i,k)=>Array.from({length:n},(_,j)=>((k+p[i]+(j+.5)/n-.5)*step[i]/a[i])**2);
 const lists=bounds.map((b,i)=>Array.from({length:2*b+1},(_,j)=>axis(i,j-b)));
 let voxels=0;
 for (const xx of lists[0]) for (const yy of lists[1]) for (const zz of lists[2]){
   if (xx[0]>1&&xx[n-1]>1&&xx.every(x=>x>1)) continue;
   let occ=0; for(const x of xx) for(const y of yy) if (x+y<=1) for(const z of zz) if(x+y+z<=1) occ++;
   if (occ / n**3 >= threshold) voxels++;
 }
 return voxels*xy*xy*dz;
}
const calibration=proto.map(dz=>avg([2.5,4,5].flatMap(r=>phases.map(p=>{let a=[r,r,r];return Math.log(meas(a,dz,p)/ref(a))}))));
const shapes={flat:[4,4,2.5],rotatedFlat:[2.5,4,4],tall:[2.5,2.5,5],roundControl:[3.5,3.5,3.5]};
const out={n,threshold,calibration,shapes:{}};
const gain=1.25**(1/3);
for(const [name,a] of Object.entries(shapes)){
 const est=[a,a.map(v=>v*gain)].map(a=>proto.map(dz=>phases.map(p=>meas(a,dz,p))));
 const groups={};
 for(const [i,j] of [[0,1],[1,0],[0,0]]){
 for(const grow of [0,1]){
 const raw=phases.map((_,p)=>est[grow][j][(p+2)%phases.length]/est[0][i][p]);
 const corr=raw.map(r=>r*Math.exp(calibration[i]-calibration[j]));
 const target=grow?1.25:1;
 groups[`${proto[i]}to${proto[j]}-truth${grow?25:0}`]=[raw,corr].map(vals=>({meanChange:avg(vals.map(v=>100*(v-1))),mae:avg(vals.map(v=>100*Math.abs(v-target))),above20:vals.filter(v=>v>=1.2).length}));
 }}
 if(est[0][0].some(x=>!Number.isFinite(x)||x<=0) || Math.abs(ref(a.map(v=>v*gain))/ref(a)-1.25)>1e-12) throw Error("invalid fixture");
 out.shapes[name]=groups;
}
return out;
}
for (const [n,t] of [[5,.5],[9,.5],[9,.6]]) console.log(JSON.stringify(run(n,t)));
```

## Preflight: separate slice thickness from slice spacing

The test above models idealized cells, not overlapping CT reconstructions. Before comparing real stacks, test that the volume calculation follows the actual slice-plane geometry. The [DICOM Image Plane Module](https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.2.html) distinguishes nominal slice thickness from center-to-center spacing and defines image position, orientation and in-plane pixel spacing.

This additional fictional check uses a constant 20 mm² section across 12 mm of depth (240 mm³). Both stacks declare 3 mm thickness. The slice planes have normal (0.6, 0, 0.8) and arrive in reverse order. The expected steps are known in this fixture; do not infer them from nominal thickness in real data.

| Stack | Position projected on normal | Nominal thickness used as step | Global Z used as step |
| --- | ---: | ---: | ---: |
| Four slices, 3 mm center-to-center | 240 mm³ | 240 mm³ | 192 mm³ |
| Eight slices, 1.5 mm center-to-center | 240 mm³ | 480 mm³ | 192 mm³ |

The wrong thickness answer shows false doubling; the wrong Z answer shows perfect agreement despite a shared 20% underestimate. The check also rejects a missing or duplicate interior slice. For actual data, validate parallel orientation, pixel spacing and grid coverage rather than silently filling an invalid stack. This check uses no scans, masks from patients, or simulated scanner physics.

Save as `phantom-spacing-preflight.js` and run with Node.js:

```js
const area = 20, thickness = 3, normal = [0.6, 0, 0.8];
const point = t => [20, 30, 40].map((v, j) => v + t * normal[j]);
const stack = (n, step) =>
  Array.from({length: n}, (_, i) => point((i + 0.5) * step)).reverse();
function volume(points, expectedStep) {
  const s = points.map(p => p.reduce((a, v, i) => a + v * normal[i], 0))
    .sort((a, b) => a - b);
  const d = s.slice(1).map((v, i) => v - s[i]);
  if (!d.length || d.some(v => Math.abs(v - expectedStep) > 1e-8))
    throw Error("Missing, duplicate, or nonuniform slice positions");
  return area * s.length * d[0];
}
for (const [n, step] of [[4, 3], [8, 1.5]]) {
  const p = stack(n, step);
  const zStep = Math.abs(p[1][2] - p[0][2]);
  const result = [volume(p, step), area*n*thickness, area*n*zStep];
  const expected = [240, n === 4 ? 240 : 480, 192];
  if (result.some((v, i) => Math.abs(v - expected[i]) > 1e-8))
    throw Error("Unexpected geometry");
  console.log(result.map(v => v.toFixed(0)).join(", "));
}
const p = stack(8, 1.5);
for (const broken of [p.filter((_, i) => i !== 3), [...p, p[3]]]) {
  let rejected = false;
  try { volume(broken, 1.5); } catch { rejected = true; }
  if (!rejected) throw Error("Invalid stack accepted");
}
console.log("missing / duplicate interior slices rejected");
```

## Equal-volume changes along different axes

This second synthetic control integrates exact ellipse area within each sampled plane to isolate slice-axis sampling. It uses different offsets and a different estimator than the voxel test above; compare rows within this control, not across the two fixtures. All three growth cases have exactly +25% analytic volume. The +20% flag is arbitrary.

| Spacing before → after | In-plane only | Through-plane only | Isotropic | Unchanged | Equal-volume rotation |
| --- | ---: | ---: | ---: | ---: | ---: |
| 3 → 1 mm | 4/6 | 3/6 | 4/6 | 0/6 | 0/6 |
| 1 → 3 mm | 3/6 | 4/6 | 4/6 | 0/6 | 0/6 |
| 3 → 3 mm | 3/6 | 3/6 | 3/6 | 1/6 | 0/6 |

Raw and corrected flag counts coincide for every pair of conditions in this fixture. At identical spacing the scalar correction cancels exactly in the ratio, so it cannot fix the unchanged-object false flag. The rank reversal across spacing directions shows why a uniformly scaled control alone misses a source of variation. Six deterministic offsets are not independent scans or an error-rate estimate. No CT images, blur, noise or clinical outcomes were modeled. [NIST's synthetic lung data work](https://www.nist.gov/system/files/documents/itl/math/hpcvg/IPC5410-Synthetic.pdf#page=4) already used known-volume ellipsoids with different orientations; novelty is not claimed.

**Archive independence check:** [PHANTOM-FDA Table 3](https://www.cancerimagingarchive.net/collection/phantom-fda/) repeats 71, 282 and 522 µL for the −630 HU 5, 8 and 10 mm spheres in Layouts 1 and 3. This flags possible reuse, not proof. Distinct layouts alone do not establish independent objects or independent reference measurements.

Run this block with Node.js. The output lists raw and corrected flag counts in table-column order.

```js
const P = [0.08, 0.23, 0.39, 0.54, 0.71, 0.92];
const base = [4, 4, 2.5], g = Math.cbrt(1.25);
const variants = [[5,4,2.5], [4,4,3.125], base.map(x=>x*g), base, [2.5,4,4]];
const truth = ([a,b,c]) => 4*Math.PI*a*b*c/3;
function estimate([a,b,c], s, p) {
  let total = 0;
  for(let k=-Math.ceil(c/s)-1; k<=Math.ceil(c/s)+1; k++) {
    const z = (k+p)*s;
    total += s*Math.PI*a*b*Math.max(0,1-(z/c)**2);
  }
  return total;
}
function calibration(s) {
  const q = [2.5,4,5].flatMap(r=>P.map(p=>{
    const x=[r,r,r]; return Math.log(estimate(x,s,p)/truth(x));
  }));
  return Math.exp(-q.reduce((a,b)=>a+b,0)/q.length);
}
variants.forEach((x,i)=>{
  if(Math.abs(truth(x)/truth(base)-(i<3?1.25:1))>1e-12) throw Error("truth");
});
for(const [from,to,expected] of [[3,1,[4,3,4,0,0]],[1,3,[3,4,4,0,0]],[3,3,null]]) {
  const out = variants.map(a=>{
    const raw = P.map((p,i)=>estimate(a,to,P[(i+2)%6])/estimate(base,from,p));
    const corrected = raw.map(x=>x*calibration(to)/calibration(from));
    return [raw,corrected].map(q=>q.filter(x=>x>=1.2).length);
  });
  if(expected && out.some(([r,c],i)=>r!==expected[i]||c!==expected[i])) throw Error("flag counts");
  if(from===to && out[3].some(n=>n!==1)) throw Error("same-spacing control");
  console.log(from,to,JSON.stringify(out));
}
```
