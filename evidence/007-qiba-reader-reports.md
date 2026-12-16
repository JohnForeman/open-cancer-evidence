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
