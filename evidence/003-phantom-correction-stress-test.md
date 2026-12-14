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
