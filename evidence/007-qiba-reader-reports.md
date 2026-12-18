# QIBA CT-1C: seven readings, not seven repeat scans

We checked individual volume readings from a physical chest phantom in the [QIBA CT-1C study](https://www.cancerimagingarchive.net/collection/qiba-ct-1c/), DOI [10.7937/K9/TCIA.2016.YXGR4BLU](https://doi.org/10.7937/K9/TCIA.2016.YXGR4BLU). This is a reproducibility and data-lineage check of an existing study, not a new imaging experiment.

We retrieved the [results-only archive](https://www.dclunie.com/data/QIBACT1C_results_actual_cleaned.tar.bz2) listed by the [RSNA study group](https://qibawiki.rsna.org/index.php/VolCT_-_Group_1C#Downloadable_Images_and_Data_Sets). The archive was 481,289 bytes (SHA-256 `74678a0fc62e7da727d9ba7280d739ac7cf28c2c31ea0192e21030fd021df903` on 2026-12-16 UTC). We read only the 462 structured reports; the archive also contained 462 segmentations and 462 presentation states. No CT images were downloaded. The two separate spreadsheet links returned HTTP 403 from this environment. No repeat flags or known-volume records were joined.

## What the individual readings show

All 462 reports contained exactly one finite positive volume in mm³ and one CT image reference in the Image Library. There were 66 site/lesion/arm groups with seven reader IDs each. Only 18 groups had a single distinct referenced CT image UID across all seven reports; 26 groups had two, 15 had three, and seven had four. Grouping by the folder labels alone does not establish a shared CT image. Conversely, different image UIDs could be slices of the same acquisition, so they do not establish repeat scans either.

Two examples where all seven reports point to the same source study UID and CT image UID:

| Group | N | Min (mm³) | Median (mm³) | Max (mm³) | Sample SD (mm³) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Duke / lesion 1 / arm 1 | 7 | 53.7396 | 54.2069 | 57.9453 | 1.4883 |
| Duke / lesion 2 / arm 1 | 7 | 581.7894 | 587.3971 | 589.7336 | 2.4832 |

For the first example, the seven recorded values spread across about **4.21 mm³**. That tells us how far apart the readings were in those reports. It does not tell us which was closer to the known volume. A shared referenced image is a provenance check, not proof that the readers used exactly the same complete volume or that there were independent repeated exposures. These are descriptive spreads, not confidence intervals, limits of agreement, scanner repeatability, or clinical performance.

Next: verify complete source-series lineage and explicitly marked repeats before calculating an acquisition-level statistic. Join true volume only through a documented physical-object key; record unmatched and ambiguous cases. This is separate from the PHANTOM-FDA reconstruction-pair question.

## Reproduce

Save the linked archive as `results.tar.bz2`, check its SHA-256 against the value above, and run the following with Python and pydicom 3.0.1. The script reads members without extracting them to disk and does not parse segmentation pixels.

```python
import collections, math, statistics, tarfile
import pydicom

CT = "1.2.840.10008.5.1.4.1.1.2"
def walk(ds):
    for node in ds.get("ContentSequence", []):
        yield node
        yield from walk(node)

groups = collections.defaultdict(list)
counts = collections.Counter()
measurement_codes = collections.Counter()
with tarfile.open("results.tar.bz2") as src:
    for member in src:
        if not member.isfile() or not member.name.endswith(".dcm"):
            continue
        *_, reader, site, lesion, arm, kind, filename = member.name.split("/")
        counts[kind] += 1
        if kind != "SR":
            continue
        ds = pydicom.dcmread(src.extractfile(member), stop_before_pixels=True)
        nodes = list(walk(ds))
        volumes = [n for n in nodes if n.get("ValueType") == "NUM"
                   and n.ConceptNameCodeSequence[0].CodeMeaning == "Volume"]
        assert len(volumes) == 1
        measurement_codes[tuple(str(volumes[0].ConceptNameCodeSequence[0].get(k)) for k in ("CodeValue","CodingSchemeDesignator"))] += 1
        mv = volumes[0].MeasuredValueSequence[0]
        assert mv.MeasurementUnitsCodeSequence[0].CodeValue == "mm3"
        v = float(mv.NumericValue)
        assert math.isfinite(v) and v > 0
        reader_ids = [n.TextValue for n in nodes if n.get("ConceptNameCodeSequence",[{}])[0].get("CodeMeaning") == "Identifier within Person Observer's Role"]
        assert reader_ids == [reader.split()[-1]]
        libraries = [n for n in nodes if n.get("ConceptNameCodeSequence",[{}])[0].get("CodeMeaning") == "Image Library"]
        assert len(libraries) == 1
        ct_uids = {str(ref.ReferencedSOPInstanceUID) for n in walk(libraries[0])
                   for ref in n.get("ReferencedSOPSequence",[]) if ref.ReferencedSOPClassUID == CT}
        assert len(ct_uids) == 1
        time_ids = [n.UID for n in nodes if n.get("ConceptNameCodeSequence",[{}])[0].get("CodeMeaning") == "Study Instance UID"]
        groups[site, lesion, arm].append((reader, ct_uids.pop(), time_ids, v))

print("file counts",dict(counts), "codes",measurement_codes)
print("group count",len(groups))
print("n reader + n CT per group",collections.Counter((len({r for r,_,_,_ in rr}), len({uid for _,uid,_,_ in rr})) for rr in groups.values()))
for k in sorted(groups):
    if k[0] == "Site Duke" and k[2] == "Arm 1":
        rs=groups[k]; vals=[v for _,_,_,v in rs]
        print(k, "same CT:",len({uid for _,uid,_,_ in rs}), "source study UIDs:",len({tuple(t) for _,_,t,_ in rs}), "min median max sd",*[round(x,4) for x in (min(vals),statistics.median(vals),max(vals),statistics.stdev(vals))])
```

## Follow-up: display series, not scan acquisitions (2026-12-18 UTC)

**Question:** Do the 48 groups with different representative CT image IDs actually contain different displayed CT series? This is the same distinction as a repeatability study separating different readings or views of one setup from fresh measurements. We re-ran the metadata audit on the same, checksum-matched QIBA results archive. No CT images were downloaded, no segmentation pixels were decoded, and no volume was recalculated.

The volume's own Image Sub-region contains a Region Raster reference to a segmentation object (SEG) and a nested presentation state (PS). For each of the 462 reports, we followed those references by DICOM object identifier, not by filename. The presentation state's Referenced Series Sequence mapped the exact Image Library CT image to one CT series in all 462 reports. In all 66 site/lesion/arm groups, the seven readers' representative images mapped to **one displayed CT series** per group. In particular, Duke / lesion 1 / arm 1 was 1 image → 1 series, and Duke / lesion 3 / arm 1 (the first mixed group in sorted order) was 2 images → 1 series.

| Distinct representative CT images | Groups | Distinct displayed CT series per group |
| ---: | ---: | ---: |
| 1 | 18 | 1 |
| 2 | 26 | 1 |
| 3 | 15 | 1 |
| 4 | 7 | 1 |

The structured reports identify the SEG objects, but none of the references explicitly gives a segment number. Each linked SEG declares one segment. None of the 462 SEG headers contained an explicit CT source-image or source-instance reference, or any explicit reference identifying the classic CT Image Storage class. This is a **negative result about the metadata in this archive**, not about whether a segmentation had source images. A presentation state links an image to a displayed series; it does not establish which CT instances contributed to every segmentation frame. See [DICOM's distinction between image references and source references](https://dicom.nema.org/medical/dicom/2024b/output/chtml/part03/sect_C.12.4.html).

**Decision:** Don't treat any of the 48 mixed-image groups as repeat acquisitions based on different representative image identifiers. And don't treat one displayed series as proof of complete segmentation lineage. To advance to a repeat-scan comparison, cross-check archive series membership and require an independent exposure key or documented repeat label; keep the segmentation-frame lineage requirement separate. The source materials are linked above with their collection attribution; no original files or individual identifiers are republished. This is a secondary analysis of an existing phantom benchmark, not a new acquisition or a clinical result.

### Reproduce the follow-up

Run with Python and pydicom 3.0.1: `python qiba_lineage.py results.tar.bz2`. The archive is read in memory; only SR, SEG and PS headers are parsed, without extracting members. The script fails on ambiguous object links, and it reports an unresolved display-series denominator rather than assuming a match.

```python
import collections
import hashlib
import io
import pathlib
import sys
import tarfile
import pydicom

CT = "1.2.840.10008.5.1.4.1.1.2"
SEG = "1.2.840.10008.5.1.4.1.1.66.4"
PS = "1.2.840.10008.5.1.4.1.1.11.1"
data = pathlib.Path(sys.argv[1]).read_bytes()
assert hashlib.sha256(data).hexdigest() == "74678a0fc62e7da727d9ba7280d739ac7cf28c2c31ea0192e21030fd021df903"

def meaning(node):
    return node.get("ConceptNameCodeSequence", [{}])[0].get("CodeMeaning")

def walk(ds):
    for node in ds.get("ContentSequence", []):
        yield node
        yield from walk(node)

def refs(ds, fields, sop_class):
    return [r for e in ds.iterall() if e.keyword in fields for r in e.value
            if r.get("ReferencedSOPClassUID") == sop_class]

def one(items):
    (item,) = items
    return item

by_uid, reports = {}, []
with tarfile.open(fileobj=io.BytesIO(data)) as src:
    for member in src:
        if not member.isfile() or not member.name.endswith(".dcm"):
            continue
        *_, reader, site, lesion, arm, kind, _ = member.name.split("/")
        if kind not in {"SR", "SEG", "PS"}:
            continue
        ds = pydicom.dcmread(src.extractfile(member), stop_before_pixels=True)
        assert ds.SOPInstanceUID not in by_uid
        by_uid[ds.SOPInstanceUID] = ds
        if kind == "SR":
            reports.append(((site, lesion, arm), reader, ds))

counts, groups = collections.Counter(), collections.defaultdict(list)
for group, reader, sr in reports:
    lib = one(n for n in walk(sr) if meaning(n) == "Image Library")
    ct = one(refs(lib, {"ReferencedSOPSequence"}, CT)).ReferencedSOPInstanceUID
    region = one(n for n in walk(sr) if meaning(n) == "Image Sub-region"
                 and any(x.get("ValueType") == "NUM" and meaning(x) == "Volume"
                         for x in n.get("ContentSequence", [])))
    raster = one(n for n in region.ContentSequence if meaning(n) == "Region Raster")
    seg_ref = one(r for r in raster.ReferencedSOPSequence if r.ReferencedSOPClassUID == SEG)
    seg = by_uid[seg_ref.ReferencedSOPInstanceUID]
    assert seg.SOPClassUID == SEG
    counts["linked SR to SEG"] += 1
    counts["explicit segment number in SR"] += "ReferencedSegmentNumber" in seg_ref
    counts["one declared segment in SEG"] += len(seg.get("SegmentSequence", [])) == 1
    counts["SEG with explicit CT source image"] += bool(refs(seg, {"SourceImageSequence", "SourceInstanceSequence"}, CT))
    counts["SEG with any explicit CT instance"] += any(
        e.keyword == "ReferencedSOPClassUID" and e.value == CT for e in seg.iterall()
    )
    ps_ref = one(r for r in seg_ref.ReferencedSOPSequence if r.ReferencedSOPClassUID == PS)
    ps = by_uid[ps_ref.ReferencedSOPInstanceUID]
    assert ps.SOPClassUID == PS
    counts["linked SR to PS"] += 1
    pairs = {(s.SeriesInstanceUID, r.ReferencedSOPInstanceUID)
             for s in ps.get("ReferencedSeriesSequence", [])
             for r in s.get("ReferencedImageSequence", [])
             if r.ReferencedSOPClassUID == CT}
    matches = {series for series, image in pairs if image == ct}
    counts["PS uniquely maps library CT image to a series"] += len(matches) == 1
    counts["PS CT references other than library CT image"] += any(image != ct for _, image in pairs)
    groups[group].append((reader, ct, one(matches) if len(matches) == 1 else None))

assert len(reports) == 462 and len(groups) == 66
assert all(len(rows) == len({r for r, _, _ in rows}) == 7 for rows in groups.values())
print(dict(sorted(counts.items())))
def summarize(rows):
    images = {i for _, i, _ in rows}
    series = {s for _, _, s in rows}
    return len(images), None if None in series else len(series)
print("counts by (distinct library images, distinct display series):",
      sorted(collections.Counter(map(summarize, groups.values())).items()))
same = ("Site Duke", "Lesion 1", "Arm 1")
mixed = next(g for g in sorted(groups) if summarize(groups[g])[0] > 1)
for g in (same, mixed):
    print(*g, summarize(groups[g]))
```
