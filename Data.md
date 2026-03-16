# Overview
The data can be found in the `data` folder in the root directory of the repository.

To drastically reduce file sizes, this dataset uses a relational structure.
CCC course data is not duplicated inside the university files.
Instead, all CCC institutions and courses are stored in a central registry (`data/colleges/cc_registry.json`),
and the university articulation files reference them using course_id and sending_id.

All keys mentioned are guaranteed to appear in their respective places.

# Concepts
## Institution Categories
- CCC - California Community College
- CSU - California State University
- UC - University of California
- AICCU - Association of Independent California Colleges and Universities


## Articulations
There are two sides to an articulation: the sending side and the receiving side.
The sending side is the CCC and the receiving side is the university.

Whatever is on the sending side is called a "**sending group**," which may be plural. 

Whatever is on the receiving side is called a "**receiving item**," which is always singular.
We say "item" instead of "course" because they are not always courses (could be random requirements, GEs, etc.).

## Sending Groups
Sending groups are groups of CCC courses that articulate to university courses.
A sending group may consist of only one member.

```
-- UCLA & De Anza --
COM SCI 33 <- [CIS 21JA]
```

Groups can sometimes be connected with "AND" or "OR" in an articulation to university courses. 

An "AND" conjunction indicates all specified sending groups are required to be completed to satisfy a
receiving item:
```
-- UCLA & Foothill --
MATH 31B <- [MATH 1B] *AND* [MATH 1C]
```

An equivalent form consisting of only one group:
```
-- UCLA & Foothill --
MATH 31B <- [MATH 1B *AND* MATH 1C]
```

An "OR" conjunction indicates that students are able to choose one of several sending groups
to satisfy a receiving item:
```
-- UC Davis & Foothill --
MAT 021A <- [MATH 1A] *OR* [MATH 1AH *AND* MATH 1AHP]
```

Multiple courses within a single group will always share the same conjunction.

However, the combinations *between* multiple groups can have differing conjunctions.
There may be an "AND" between two groups and an "OR" between another two. For example:

```
-- Made-up but this scenario is actually on ASSIST --
XXX <- [POLS C1000] *AND* [POLI 2] *OR* [POLI 5]
```

Does this mean you can choose between [POLS C1000 and POLI 2] **OR** [POLI 5],
or does it mean you have to take [POLS C1000] **AND** either [POLI 2 or POLI 5]?

This is likely due to a mistake when they inputted courses into ASSIST because the resulting articulation is 
ambiguous, but we have to support it anyway.

## Receiving Items
There are three different kinds of receiving items: course, series, and requirement.

### Course
A receiving course is just a single university course. 

All of the examples in [Sending Groups](#sending-groups) have a receiving course on the left side.

### Series
A receiving series is made up of multiple university courses connected with "AND" or "OR."

UC Berkeley's BIOLOGY 1A **AND** 1AL is an example of an "AND" series. 
Upon completion of one or more courses at a CCC,
a student will receive credit for both BIOLOGY 1A and BIOLOGY 1AL.

UCLA's STATS 10 **OR** STATS 13 is an example of an "OR" series. 
Completion of the corresponding sending course(s) will grant credit for only one of them. 
More information can be found on the actual articulation agreement.

### Requirement
A receiving requirement can further be split up into two types:
miscellaneous requirements and general education requirements.

#### Miscellaneous
Miscellaneous requirements are not necessarily specific university courses; 
rather, they are more like categories or knowledge areas.

For example, UCLA's Aerospace Engineering, B.S. agreement has two miscellaneous requirements:
- "English composition courses"
- "Computer programming courses: C, C++, Java or Matlab"

Courses used to satisfy these requirements may not exactly have articulations to UCLA courses, but are sufficient to
satisfy a certain knowledge area.

Miscellaneous requirements may not always have any articulations despite there existing CCC courses that would most
definitely satisfy the requirement. These kinds of courses are usually something like "Equivalent To The Third Level 
Of A Foreign Language."
In these cases, the admissions office will evaluate an applicant's coursework during 
application review and will determine if the courses they took satisfy the requirement.

#### General Education
These are self-explanatory.

UC Berkeley's General Education/Breadth agreement contains several examples:
- A&L-Arts and Literature
- BS-Biological Science
- HS-Historical Studies
- IS-International Studies
- P&V-Philosophy and Values
- PS-Physical Science
- S&BS-Social and Behavioral Sciences

# Data Folder Layout
Here is the general structure of the `data` folder.

```
data
├── institutions.json
├──colleges
│   └──cc_registry.json
└──universities
    ├── University of California, Berkeley
    │   ├── Majors
    │   │   ├── majors.json
    │   │   └── Aerospace Engineering, B.S..json
    │   ├── Subjects
    │   │   ├── subjects.json
    │   │   └── subj_AFRICAM.json
    │   └── GEs
    │       └── ge_categories.json
    └── other universities...
```

Each university has its own folder in `data/universities` with the same name as the `name` in its institution entry. 
For example, UC Berkeley's folder would be `data/universities/University of California, Berkeley`.

Due to the presence of special characters, be sure to encode URLs.

Due to Windows OS restrictions on reserved filenames (like `CON`), subject JSON files inside the
`Subjects/` directory are prefixed with `subj_`. Thanks, California Baptist University.

# Institutions & CC Registry
## Institutions

All institutions available on ASSIST are located in the `data/institutions.json` file.

<details>
<summary>Sample</summary>

```
[
    {
        "id": 1,
        "name": "California State University, Maritime Academy",
        "category": "CSU"
    },
    {
        "id": 2,
        "name": "Evergreen Valley College",
        "category": "CCC"
    },
    {
        "id": 79,
        "name": "University of California, Berkeley",
        "category": "UC"
    },
    {
        "id": 227,
        "name": "Santa Clara University",
        "category": "AICCU"
    }
]
```

</details>

This data is stored as an array of `Institution` objects.

| Key        | Type   | Description                               |
|------------|--------|-------------------------------------------|
| `id`       | Number | ID number of the institution              |
| `name`     | String | Latest name available for the institution |
| `category` | String | Any of `CCC`, `CSU`, `UC`, or `AICCU`     |

## CC Registry
Because this dataset is relational, all CCC course data is centralized in `data/colleges/cc_registry.json`.
You must use the `sending_id` and `course_id` found in university files to look up the full details here.

<details>
<summary>Sample</summary>

```
{
  "colleges": {
    "113": "De Anza College",
    "51": "Foothill College"
  },
  "courses": {
    "205312": {
      "prefix_desc": "Economics",
      "prefix": "ECON",
      "number": "101",
      "title": "Principles of Economics: Macro-Economics",
      "min_units": 3.0,
      "max_units": 3.0,
      "course_id": 205312,
      "prefix_id": 1288
    }
  }
}
```
</details>


| Key        | Type | Description                              |
|------------|------|------------------------------------------|
| `colleges` | dict | Key: CCC `id`, Value: CCC `name`         |
| `courses`  | dict | Key: `course_id`, Value: `Course` object |

# Subjects
The `subjects.json` file for each university stores all of the subjects for each university.

<details>
<summary>Sample</summary>

```
[
    {
        "name": "African American Studies"
        "prefix": "AFRICAM"
    },
    {
        "name": "Ancient Greek & Roman Studies"
        "prefix": "AGRS"
    }
]
```

</details>

This data is stored as an array of `Subject` objects.

| Key      | Type   | Description                                                         |
|----------|--------|---------------------------------------------------------------------|
| `name`   | String | The official name of the subject                                    |
| `prefix` | String | A shortened version of the subject that precedes each course number |


Each of the subjects is stored in the same folder, named by their prefix. (e.g., `subj_AFRICAM.json`).

# Course
<details>
<summary>Sample</summary>

```
{
    "prefix_desc": "Economics",
    "prefix": "ECON",
    "number": "101",
    "title": "Principles of Economics: Macro-Economics",
    "min_units": 3.0,
    "max_units": 3.0,
    "course_id": 205312,
    "prefix_id": 1288
}
```

</details>

| Key           | Type   | Description                                             |
|---------------|--------|---------------------------------------------------------|
| `prefix_desc` | String | The prefix description (basically just department name) |
| `prefix`      | String | Prefix of the course                                    |
| `number`      | String | Course number                                           |
| `title`       | String | Official name of the course                             |
| `min_units`   | Number | Minimum number of units                                 |
| `max_units`   | Number | Maximum number of units                                 |
| `course_id`   | Number | A unique identifier for this course                     |
| `prefix_id`   | Number | A unique identifier for the prefix                      |

# Receiving Items
Receiving items can take on one of four types: `Course`, `Series`, `Requirement`, or `GeneralEducation`.

## Receiving Course
A standard receiving course on the university side.

<details>
<summary>Sample</summary>

```
{
    "prefix_desc": "Biology",
    "prefix": "BIOLOGY",
    "number": "1B",
    "title": "General Biology (Plant Form & Function, Ecology, Evolution)",
    "min_units": 4.0,
    "max_units": 4.0,
    "course_id": 351700,
    "prefix_id": 4895,
    "articulations": []
}
```

</details>

The keys are the same as `Course` except with `articulations`.

| Key             | Type   | Description                                                     |
|-----------------|--------|-----------------------------------------------------------------|
| `articulations` | Array  | Array of articulations                                          |


## Series
The `SERIES` type denotes a series of courses.

<details>
<summary>Sample</summary>

```
{
    "name": "BIOLOGY 1A, BIOLOGY 1AL",
    "notes": [],
    "conjunction": "AND",
    "courses": [
        {
            "prefix_desc": "Biology",
            "prefix": "BIOLOGY",
            "number": "1A",
            "title": "General Biology Lecture (Cells, Genetics, Animal Form & Function)",
            "min_units": 3.0,
            "max_units": 3.0,
            "course_id": 275173,
            "prefix_id": 4895,
            "notes": []
        },
        {
            "prefix_desc": "Biology",
            "prefix": "BIOLOGY",
            "number": "1AL",
            "title": "General Biology Laboratory",
            "min_units": 2.0,
            "max_units": 2.0,
            "course_id": 326365,
            "prefix_id": 4895,
            "notes": []
        }
    ],
    "articulations": []
}
```

</details>

| Key             | Type   | Description                                                  |
|-----------------|--------|--------------------------------------------------------------|
| `conjunction`   | String | The conjunction separating the courses. Either `AND` or `OR` |
| `courses`       | Array  | Array of `Course` objects that make up the series            |
| `articulations` | Array  | Array of articulations                                       |

## Receiving Requirement/GE
These objects represent broader categories or general education requirements.

<details>
<summary>Requirement Sample</summary>

```
{
    "name": "Courses that satisfy Reading & Composition A",
    "articulations": []
}
```

</details>

<details>
<summary>GE Sample</summary>

```
{
    "area_type": "University",
    "code": "A&L",
    "name": "A&L-Arts and Literature",
    "articulations": []
}
```

</details>

| Key             | Type   | Description                                                                    |
|-----------------|--------|--------------------------------------------------------------------------------|
| `area_type`     | String | (GE Only) The scope of the GE requirement (university, IGETC, Cal-GETC, CSUGE) |
| `code`          | String | (GE Only) The abbreviation or short code of the GE                             |
| `name`          | String | The name/description of the requirement                                        |
| `articulations` | Array  | Array of articulations                                                         |

# Sending Articulations
This is where the relational mapping takes place. The `articulations` array inside a receiving item
contains `ArticulationItem` objects.

## Full Articulation Item

<details>
<summary>Sample</summary>

```
{
    "sending_id": 110,
    "articulation": {
        "notes": [],
        "conjunctions": null,
        "items": [
            {
                "notes": [],
                "conjunction": null,
                "courses": [
                    {
                        "course_id": 267344,
                        "notes": []
                    }
                ]
            }
        ]
    },
    "contexts": [
        "Major Agreement",
        "Department: Agribusiness and Food Industry Management"
    ]
}
```

</details>


| Key            | Type   | Description                                                              |
|----------------|--------|--------------------------------------------------------------------------|
| `sending_id`   | Number | The ID of the sending college (look up the name in `cc_registry.json`)   |
| `articulation` | Object | The `SendingArticulation` object mapping out the required sending groups |
| `contexts`     | Array  | List of where the articulation is sourced from                           |


## Sending Articulation

<details>
<summary>Sample</summary>

```
{
    "notes": [],
    "conjunctions": null,
    "items": []
}
```

</details>

| Key            | Type  | Description                                                                        |
|----------------|-------|------------------------------------------------------------------------------------|
| `notes`        | Array | Notes at the articulation level                                                    |
| `conjunctions` | Array | Conjunctions separating each group (`AND`/`OR`). `null` if there is only one group |
| `items`        | Array | Array of sending groups (`SendingSeries` objects)                                  |

## Sending Group (Sending Series)
Inside the `items` array of a Sending Articulation are Sending Groups/Sending Series.
A group/series contains one or more CCC courses.

*Note: If a group only has one course, the `conjunction` will be `null`.*

<details>
<summary>Sample</summary>

```
{
    "notes": [],
    "conjunction": null,
    "courses": [
        {
            "course_id": 204964,
            "notes": []
        }
    ]
}
```

</details>

| Key           | Type   | Description                                                              |
|---------------|--------|--------------------------------------------------------------------------|
| `notes`       | Array  | Notes at the group level                                                 |
| `conjunction` | String | The conjunction separating the courses (`AND`/`OR`). `null` if only one. |
| `courses`     | Array  | Array of sending courses                                                 |


## Sending Course
A reference to the actual CCC courses. You must look up the `course_id` in the `cc_registry.json`
file to get the prefix, number, and title.

<details>
<summary>Sample</summary>

```
{
    "course_id": 204964,
    "notes": []
}
```

</details>

| Key         | Type   | Description                                                 |
|-------------|--------|-------------------------------------------------------------|
| `course_id` | Number | The ID of the course. Requires lookup in `cc_registry.json` |
| `notes`     | Array  | Course-specific notes                                       |
