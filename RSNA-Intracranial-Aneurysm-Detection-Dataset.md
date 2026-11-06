# Radiological Society of North America - Intracranial Aneurysm Detection Dataset (RSNA-ICA)

**Version 2.0** · Released 2026-10-30 · DOI [10.1148/dataset.ica.2026](https://doi.org/10.1148/dataset.ica.2026) · [Download from MIRA](https://imaging.rsna.org/dataset/7)

---

## Description

RSNA-ICA is a large, multinational, expert-annotated dataset for the detection and localization
of saccular intracranial aneurysms. It spans computed tomography angiography (CTA), magnetic
resonance angiography (MRA), and conventional brain MRI — T2-weighted and post-contrast
T1-weighted — the latter included so that models can be developed for opportunistic screening on
examinations acquired for unrelated clinical indications, where aneurysms are visible but
considerably harder to detect.

The dataset was assembled for the 2025 RSNA Intracranial Aneurysm Detection Challenge in
collaboration with the American Society of Neuroradiology, the Society of NeuroInterventional
Surgery, and the European Society of Neuroradiology.

### Contents

| | |
|---|---:|
| Series | 5,041 |
| Patients | 3,251 |
| Studies | 3,996 |
| Contributing institutions | 21 |
| Aneurysm-positive series | 2,153 |
| Annotated aneurysms | 2,609 |
| Series with 3D vascular segmentations | 178 |

**Modality** — CTA 2,073 · MRA 1,483 · MRI T2 1,122 · MRI T1 post-contrast 363

**Cohorts** — there is no `split` column; `Site_ID` tells them apart:

| Cohort | `Site_ID` | Series |
|---|---|---:|
| Challenge training set | `SITE_01`–`SITE_18` | 4,346 |
| Post-challenge out-of-distribution cohort | `SITE_19`–`SITE_21` | 695 |

### The test sets are not in this release

The challenge public and private test sets — 2,161 series — are not included, as imaging or as
labels. They remain hosted on Kaggle and continue to score submissions, so they stay usable as an
uncontaminated benchmark for new methods. To evaluate against them, implement the inference server
in `kaggle_evaluation/` and submit a notebook to the competition; submissions after the deadline
are scored against the same hidden test set but do not enter the official ranking. You will then receive a
score from submission. `kaggle_evaluation/` keeps Kaggle's three unlabelled example series from the
public test set.

### Files and fields

| Path | Contents |
|---|---|
| `dataset.csv` | one row per series: 5,041 rows, 25 columns |
| `dataset_localizers.csv` | one row per aneurysm: 2,609 rows, 11 columns |
| `series/<SeriesInstanceUID>/<SOPInstanceUID>.dcm` | the DICOM images, one folder per series |
| `segmentations/` | arterial-location segmentations for 178 series: 356 NIfTI files |
| `kaggle_evaluation/` | the challenge's evaluation harness and its three example series, unlabelled, from the public test set |
| `CHECKSUMS.txt` | SHA-256 checksums: 5,400 entries |
| `README.md` | the release card: version, files, how to verify a copy, usage notes, changes, citation |

**`dataset.csv`** — `SeriesInstanceUID`, `PatientGroupID`, `StudyGroupID`, `PatientAge`,
`PatientSex`, `Race`, `Ethnicity`, `Modality`, 13 location columns, `Aneurysm Present`, `Site_ID`,
`PatientID`, `StudyInstanceUID`. A location column is `1` where an aneurysm is present at that
location on that series, else `0`: the columns record **presence, not count**. `Aneurysm Present`
is `1` if any location is `1`.

**`dataset_localizers.csv`** — `SeriesInstanceUID`, `PatientGroupID`, `StudyGroupID`,
`SOPInstanceUID`, `Modality`, `coordinates`, `location`, `size_grade`, `Site_ID`, `PatientID`,
`StudyInstanceUID`. One row per aneurysm, so a series with two aneurysms in one location appears
once in the location columns and with two separate entries in this file. `size_grade` is `<3 mm` (662) or `>=3 mm` (1,947). `coordinates` is an in-plane position `{'x': …, 'y': …}`;
for multi-frame series it also carries `'f'`, a **0-indexed** frame number (143 rows).

**`segmentations/`** — two NIfTI files per series: `<SeriesInstanceUID>.nii`, the image volume that
was segmented, and `<SeriesInstanceUID>_cowseg.nii`, its label map (16-bit integer; `0` background,
`1`–`13` the arterial locations). Each label map shares the grid of the image volume stored with it;
to place a pair on its DICOM series, use the NIfTI header's orientation (`sform`), not the voxel
order. Where an aneurysm was visible on a segmented series it is included in the segmentation of
its parent vessel. The segmentations were produced with MONAI Label and a model pretrained on
segmentations adjusted from the TopCoW dataset, then reviewed and approved by neuroradiologists.

**Identifiers** — group by `PatientGroupID` and `StudyGroupID`, provided in both CSV files. The
grouping is hierarchical: every series belongs to one study and every study to one patient; no
patient or study spans two sites. `PatientID` and
`StudyInstanceUID`, the last two columns, are the values in the DICOM headers, kept as a direct
cross-reference to the imaging. At the challenge-era sites the challenge release anonymized both at
the series level (4,346 distinct values for 4,346 series), so **do not count or group patients or
studies by them**. `SeriesInstanceUID` and `SOPInstanceUID` are unchanged from the challenge
release.

### Label values

`PatientAge` is an integer 18–89, capped at 89, or `Not Reported`. `PatientSex` is `Female`, `Male`
or `Not Reported`. `Race` and `Ethnicity` use a closed enumeration whose only missing-data value is
`Not Reported` where not provided by data contributors. The DICOM headers carry `PatientAge`
and `PatientSex` as each site's de-identification left them; the dataset's values for both are
those in `dataset.csv` (see [Usage notes](#usage-notes)).

The thirteen locations: left and right infraclinoid internal carotid artery; left and right
supraclinoid internal carotid artery; left and right middle cerebral artery; anterior
communicating artery; left and right anterior cerebral artery; left and right posterior
communicating artery; basilar tip; other posterior circulation.

### Annotations

Annotators worked with fifteen labels; left and right posterior cerebral artery were consolidated
into *other posterior circulation* for release. Clinoid, ophthalmic and supraclinoid ICA segments
are grouped as supraclinoid ICA; lacerum, petrous and cavernous segments as infraclinoid ICA;
proximal and distal ACA as ACA. Aneurysm location is classified by vessel of origin — an aneurysm
at a side-branch junction is assigned to the branch artery.

### Annotation process

Sites supplied initial labels from clinical health records, deidentified and matched to DICOM imaging metadata identifiers. Radiologist annotators recruited through RSNA independently reviewed the same series without access to those labels, placing instance-level coordinate annotations per aneurysm. All annotators completed a training module and demonstrated accuracy on fifteen
test cases before contributing. Discordant cases, and cases with a single source of labelling then underwent extensive adjudication.

### Usage notes

- **Site identifiers are pseudonymous.** `Site_ID` values do not correspond to the order in which
  institutions are listed below.
- **The frame index lives inside the coordinate record**, as `'f'`, 0-indexed. Searching for a frame
  column finds nothing; that is not evidence that frame information is absent.
- **Some series are Enhanced MR multi-frame objects.** Check their shared functional groups for metadata such as orientation: these
  instances carry no top-level `ImageOrientationPatient`. For these series a localizer's `'f'` is a
  0-indexed frame.
- **Header age and sex.** The DICOM headers carry age and sex as each site's de-identification left
  them: at most sites the header age is rounded to five years, and some sites wrote no age, or no
  sex or `O`.

### Release history

| Version | Released | DOI | Summary |
|---|---|---|---|
| 2.0 | 2026-10-30 | [10.1148/dataset.ica.2026](https://doi.org/10.1148/dataset.ica.2026) | Post-challenge cohort added; label corrections and grouping identifiers; DICOM header de-identification completed |
| 1.0 | 2026-01-26 | [10.1148/dataset.ica.2026](https://doi.org/10.1148/dataset.ica.2025) | The challenge training set as first published on MIRA: `train.csv` and `train_localizers.csv`, the files distributed on Kaggle |

**Changes in version 2.0:**

- **Added:** the post-challenge cohort, 695 series from `SITE_19`–`SITE_21`.
- **Withdrawn:** two challenge-era series with severe artifacts.
- **Renamed and extended:** `train.csv` is now `dataset.csv`, adding `PatientGroupID`,
  `StudyGroupID`, `Race`, `Ethnicity`, `Site_ID`, `PatientID` and `StudyInstanceUID`;
  `train_localizers.csv` is now `dataset_localizers.csv`, adding `PatientGroupID`, `StudyGroupID`,
  `Modality`, `size_grade`, `Site_ID`, `PatientID` and `StudyInstanceUID`.
- **Labels:** after post-competition expert review and sign-off, 26 values changed in 14
  challenge-era series: 14 locations added, 11 removed, and one series changed from negative to
  positive.
- **Localizers:** challenge-era localizers went from 2,254 to 2,252, with changes in 24 series:
  12 removed, 10 added, 4 moved within their image and 5 assigned to a different location.
- **Demographics:** `Race` and `Ethnicity` are new; challenge-era age and sex are as in version 1.0.
- **Segmentations:** unchanged — the same 178 pairs as version 1.0.

### Contributing institutions

Listed alphabetically. **This order does not correspond to `Site_ID` numbering.**

Aga Khan University Hospital · Chiang Mai University · China Medical University Hospital ·
Duke University · Fleni Hospital, Argentina · Gold Coast University Hospital ·
Hacettepe University · Hospital Regional Universitario de Málaga · Intermed Hospital ·
Koç University Hospital · Liverpool Hospital · Memorial University of Newfoundland ·
Philippine General Hospital · Prince Sultan Military Medical City · Queen's University ·
UC Irvine · UCSF · UH Cleveland · Ümraniye Training and Research Hospital ·
University of Sarajevo · University of Utah

---

## License

Access requires acceptance of the **RSNA MIRA Dataset Research Use Agreement** and individual user
registration at [imaging.rsna.org](https://imaging.rsna.org/dataset/7).

- Permitted without charge for **personal, non-commercial research only**. Commercial use, sale or
  other monetization is prohibited.
- **You may not redistribute, publish or reproduce** any portion of the dataset, and **you may not
  share the download link.** Each user within an organization must register individually.
- You may not modify, reverse engineer, decompile, or create derivative works from the dataset, nor
  remove or alter proprietary notices.
- **You will not attempt to re-identify any data subject.** Re-identification is strictly
  prohibited and any re-identification must be reported to RSNA immediately.
- **Research Use Only.** Not reviewed or approved by the US Food and Drug Administration. Data or
  images generated using this dataset must never be used or relied upon in the diagnosis or
  provision of patient care.
- Provided **AS IS**, without warranty of any kind. Governed by the laws of Illinois.

Full terms: on the MIRA dataset page, [imaging.rsna.org/dataset/7](https://imaging.rsna.org/dataset/7), where each user accepts them before download.

### Citation

```
Rudie J, Calabrese E, Ball R, Chang P, Chen R, Colak E, Correia de Verdier M, Prevedello L, Richards T, Saluja R, Zaharchuk G, Sho J, Vazirabad M (2026). Radiological Society of North America - Intracranial Aneurysm Detection Dataset (RSNA-ICA), version 2.0 [Data set]. Radiological Society of North America. https://doi.org/10.1148/dataset.ica.2026
```

---

## Tutorial

### Load the labels

```python
import pandas as pd

df  = pd.read_csv("dataset.csv")
loc = pd.read_csv("dataset_localizers.csv")

POST_CHALLENGE = {"SITE_19", "SITE_20", "SITE_21"}
df["cohort"] = df.Site_ID.map(lambda s: "post-challenge" if s in POST_CHALLENGE else "training")

print(len(df), "series,", df.PatientGroupID.nunique(), "patients,", df.StudyGroupID.nunique(), "studies")
print(df.groupby("cohort").size())
```

### Group by patient, not by series

A patient may contribute several series, in more than one modality, and sometimes more than one
study. Splitting on series leaks the same patient across folds.

```python
from sklearn.model_selection import GroupKFold

train = df[df.cohort == "training"]
for fold, (tr, va) in enumerate(GroupKFold(5).split(train, groups=train.PatientGroupID)):
    ...
```

Group on `PatientGroupID`. At the challenge-era sites the header `PatientID` is unique to each
series, so grouping on it would split nothing.

### Read an aneurysm coordinate, including the frame

```python
import ast

rec = ast.literal_eval(loc.coordinates.iloc[0])   # {'x': …, 'y': …} or {'x': …, 'y': …, 'f': …}
x, y = rec["x"], rec["y"]
frame = rec.get("f")        # 0-indexed frame for multi-frame series; None for single-frame
```

`SOPInstanceUID` identifies the DICOM instance; append `.dcm` for the file name.

### Evaluate out-of-distribution generalization

```python
dev = df[df.cohort == "training"]
ood = df[df.cohort == "post-challenge"]     # SITE_19, SITE_20, SITE_21: unseen institutions
```

### Load a multi-frame series correctly

An Enhanced MR object carries each functional group either in the shared functional groups, for
every frame, or in each frame's item of the per-frame functional groups. Look in both:

```python
import pydicom

def functional_group(ds, frame, keyword):
    """The item of a functional group that applies to one frame (0-indexed)."""
    items = [ds.PerFrameFunctionalGroupsSequence[frame]]
    items += list(ds.get("SharedFunctionalGroupsSequence", []))
    for item in items:
        seq = item.get(keyword)
        if seq:
            return seq[0]
    return None

ds = pydicom.dcmread(path)
if ds.SOPClassUID == "1.2.840.10008.5.1.4.1.1.4.1":        # Enhanced MR Image
    orientation = functional_group(ds, frame, "PlaneOrientationSequence").ImageOrientationPatient
    position    = functional_group(ds, frame, "PlanePositionSequence").ImagePositionPatient
else:
    orientation = ds.ImageOrientationPatient
    position    = ds.ImagePositionPatient
```

### Verify your download

First compare the zip's SHA-256 with the one on the [MIRA dataset page](https://imaging.rsna.org/dataset/7): `shasum -a 256`
on macOS or Linux, `Get-FileHash` in PowerShell. After unpacking, `CHECKSUMS.txt` lists a SHA-256 for each
label file, each segmentation file and `README.md`, and one for each series: the SHA-256 of the
series' `.dcm` files concatenated in sorted file-name order.

```python
import hashlib, pathlib

def series_digest(folder):
    h = hashlib.sha256()
    for p in sorted(pathlib.Path(folder).glob("*.dcm"), key=lambda p: p.name):
        h.update(p.read_bytes())
    return h.hexdigest()
```

A copy is complete and unaltered when every line matches.

---

## Download

The dataset is distributed through MIRA: **<https://imaging.rsna.org/dataset/7>**

Registration and acceptance of the Research Use Agreement are required. Download links are
personal and must not be shared; other users in your organization must register individually.

The release is one package, a zip archive, listed with its SHA-256 on the [MIRA dataset page](https://imaging.rsna.org/dataset/7). It holds
the two label files with `README.md` and `CHECKSUMS.txt` at the top of the release, the DICOM
images under `series/` (5,041 series), the segmentations under `segmentations/` (178 series, 356
files) and Kaggle's evaluation harness under `kaggle_evaluation/`: 1,184,020 files in all. The
label files are about 2.1 MB; the whole release is about 356 GB. The zip stores its files without
compression, so unpacking needs about as much space again, and it uses Zip64: unpack it with a
tool that supports Zip64, such as 7-Zip.
