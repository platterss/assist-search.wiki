# Overview
The data can be found in the `data` folder in the root directory of the repository.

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

Whatever is on the sending side is called a "**sending course**," which may be plural. 

Whatever is on the receiving side is called a "**receiving item**," which is always singular.
We use the term "item" instead of "course" because they are not always courses.

## Sending Courses
Sending courses are CCC courses that articulate to university courses. 

```
UCLA COM SCI 33 <- De Anza CIS 21JA
```

These courses can sometimes be connected with "AND" or "OR" in an articulation to university courses. 

An "AND" conjunction indicates all sending courses are required to be completed to satisfy a
receiving item:

```
UCLA MATH 31B <- Foothill MATH 1B *AND* MATH 1C
```

An "OR" conjunction indicates that students are able to choose one of several sending courses
to satisfy a receiving item:
```
UCLA MATH 31A <- De Anza STAT C1000 *OR* STAT C1000H *OR* MATH 17
```

### Sets
Conceptually, all sending courses are in a "Set." Sets can be made up of one or more sending courses.
Each of the examples above contain one Set each.

If a Set contains multiple courses, the conjunction between each course will always be the same.

### Groups
Sets can be combined with sending courses or other Sets. 
When a combination involves a Set, it is called a "Group."

In this example of a Group, each Set is wrapped in brackets.

```
UCLA COM SCI 32 <- De Anza [CIS 22C *OR* CIS 22CH] *AND* [CIS 22A *OR* CIS 22B *OR* CIS 22BH *OR* CIS 27 *OR* CIS 29]
```

For our purposes, Groups can only contain Sets. They will never contain other Groups.

Unlike Sets, Groups can have differing conjunctions.
There may be an "AND" between two Sets and "OR" between another two.
At this point in time, the only university that does this is Cal Poly SLO.

As a result, some of their articulations are extremely difficult to understand.

## Receiving Items
There are three different kinds of receiving items: course, series, and requirement.

### Course
A receiving course is just a single university course. 

All of the examples in [Sending Courses](#sending-courses) have a receiving course on the left side.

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
├── California Polytechnic University, Humboldt
│   ├── subjects.json
│   ├── # MISC-REQS #
│   │   └── courses.json
│   ├── ANTH
│   │   └── courses.json
│   ├── ART
│   │   └── courses.json
│   └── other subjects...
├── California Polytechnic University, Pomona
│   ├── subjects.json
│   ├── ABM
│   │   └── courses.json
│   ├── ACC
│   │   └── courses.json
│   ├── AG
│   │   └── courses.json
│   ├── other subjects...
└── other universities...
```

Each university has their own folder in `data` with the same name as the `name` in their institution entry. 
For example, UC Berkeley's folder would be `data/University of California, Berkeley`.

Due to the presence of special characters, be sure to encode URLs.

Each university folder contains:
- a `subjects.json`, and
- folders for each subject, each containing a `courses.json`

Keep in mind that CCCs do not get their own folders since there wouldn't be anything to store in them.

# Institutions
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


# Subjects
The `subjects.json` file for each university stores all of the subjects for each university.

<details>
<summary>Sample</summary>

```
[
    {
        "prefix": "# GE-REQS #",
        "name": "General Education Requirements"
    },
    {
        "prefix": "# MISC-REQS #",
        "name": "Miscellaneous Requirements"
    },
    {
        "prefix": "AFRICAM",
        "name": "African American Studies"
    },
    {
        "prefix": "AGRS",
        "name": "Ancient Greek & Roman Studies"
    }
]
```

</details>

This data is stored as an array of `Subject` objects.

| Key      | Type   | Description                                                         |
|----------|--------|---------------------------------------------------------------------|
| `prefix` | String | A shortened version of the subject that precedes each course number |
| `name`   | String | The official name of the subject                                    |

There are two "subjects" that are not actual subjects and are created by the program: `# GE-REQS #` and `# MISC-REQS #`. 
The prefixes for these two are surrounded in hashtags to differentiate themselves from the normal subjects
(and to put them first in the list).

`# GE-REQS #` encompasses the general education requirements for the university, if any are provided.

`# MISC-REQS #` encompasses miscellaneous requirements.

These special subjects may not appear if they are not found in any articulation agreements.

Each of the subjects is stored in folders inside the university folder, named by their prefix.
Each subject folder contains a singular `courses.json` file.

# Courses
The `courses.json` file inside each subject folder contains all of that subject's courses on the university's side.
For example, the `courses.json` in a university's `MATH` folder will store only mathematics classes.

This data is stored as an array of `ReceivingItem` objects, which can be one of three different types.

## Basic Course
A `BasicCourse` is the basic form of sending and receiving courses.

<details>
<summary>Sample</summary>

```
{
    "subject": "Biology",
    "prefix": "BIOLOGY",
    "number": "1A",
    "key": "BIOLOGY 1A",
    "title": "General Biology Lecture (Cells, Genetics, Animal Form & Function)",
    "min_units": 3.0,
    "max_units": 3.0
}
```

</details>

| Key             | Type   | Description                                                     |
|-----------------|--------|-----------------------------------------------------------------|
| `subject`       | String | Subject of the course                                           |
| `prefix`        | String | Prefix of the course                                            |
| `number`        | String | Number of the course                                            |
| `key`           | String | The official course code (essentially just `prefix` + `number`) |
| `title`         | String | Official name of the course                                     |
| `min_units`     | Number | Minimum number of units                                         |
| `max_units`     | Number | Maximum number of units                                         |


# Receiving Types
Receiving items can take on one of four types: `COURSE`, `SERIES`, `MISCELLANEOUS`, or `GE`.

Each object always contains a key `type` where the value is one of the four types above. The type will determine
the rest of the keys available in the object.

## Course
The `COURSE` type denotes a singular course.

<details>
<summary>Sample</summary>

```
{
    "type": "COURSE",
    "subject": "Biology",
    "prefix": "BIOLOGY",
    "number": "1B",
    "key": "BIOLOGY 1B",
    "title": "General Biology (Plant Form & Function, Ecology, Evolution)",
    "min_units": 4.0,
    "max_units": 4.0,
    "articulations": []
}
```

</details>

The keys are the same as `BasicCourse` except with two additional fields: `type` (discussed previously) and 
`articulations`.

| Key             | Type   | Description                                                     |
|-----------------|--------|-----------------------------------------------------------------|
| `articulations` | Array  | Array of articulations                                          |


## Series
The `SERIES` type denotes a series of courses.

<details>
<summary>Sample</summary>

```
{
    "type": "SERIES",
    "key": "BIOLOGY 1A + 1AL",
    "conjunction": "AND",
    "courses": [
        {
            "subject": "Biology",
            "prefix": "BIOLOGY",
            "number": "1A",
            "key": "BIOLOGY 1A",
            "title": "General Biology Lecture (Cells, Genetics, Animal Form & Function)",
            "min_units": 3.0,
            "max_units": 3.0
        },
        {
            "subject": "Biology",
            "prefix": "BIOLOGY",
            "number": "1AL",
            "key": "BIOLOGY 1AL",
            "title": "General Biology Laboratory",
            "min_units": 2.0,
            "max_units": 2.0
        }
    ],
    "articulations": []
}
```

</details>

| Key             | Type   | Description                                                                                |
|-----------------|--------|--------------------------------------------------------------------------------------------|
| `key`           | String | All course codes separated by a "+". Courses with the same prefix do not repeat the prefix |
| `conjunction`   | String | The conjunction separating the courses. Either `AND` or `OR`                               |
| `courses`       | Array  | Array of `BasicCourse` objects that make up the series                                     |
| `articulations` | Array  | Array of articulations                                                                     |

## Miscellaneous/GE

Both `MISCELLANEOUS` and `GE` are of the `ReceivingRequirement` type.

<details>
<summary>Miscellaneous Sample</summary>

```
{
    "type": "MISCELLANEOUS",
    "key": "Courses that satisfy Reading & Composition A",
    "articulations": []
}
```

</details>

<details>
<summary>GE Sample</summary>

```
{
    "type": "GE",
    "key": "A&L-Arts and Literature",
    "articulations": []
}
```

</details>

| Key             | Type   | Description                             |
|-----------------|--------|-----------------------------------------|
| `key`           | String | Name of the requirement                 |
| `articulations` | Array  | Array of articulations                  |

# Sending Articulations
## Sending Course
A sending course is just one CCC course.

<details>
<summary>Sample</summary>

```
{
    "subject": "Engineering",
    "prefix": "ENGR",
    "number": "16",
    "key": "ENGR 16",
    "title": "Designing Information Devices and Systems 1",
    "min_units": 4.0,
    "max_units": 4.0,
    "notes": [
        "Must complete an additional university course after transfer to satisfy this requirement"
    ]
}
```

</details>

`SendingCourse` inherits from `BasicCourse` and has an extra `notes` key.

| Key     | Type  | Description                                                                    |
|---------|-------|--------------------------------------------------------------------------------|
| `notes` | Array | Any additional notes for the course (partial articulation, minimum grade, etc) |

## Set Articulation
Set articulations are Sets of sending courses. There can be one or multiple.

<details>
<summary>Sample</summary>

Here is a Set consisting of one sending course:
```
{
    "type": "SET",
    "conjunction": null,
    "items": [
        {
            "subject": "Engineering",
            "prefix": "ENGR",
            "number": "43",
            "key": "ENGR 43",
            "title": "Electrical Circuits and Devices",
            "min_units": 4.0,
            "max_units": 4.0,
            "notes": []
        }
    ],
    "notes": []
}
```

Here is a Set consisting of two sending courses:

```
{
    "type": "SET",
    "conjunction": "AND",
    "items": [
        {
            "subject": "Engineering",
            "prefix": "ENGIN",
            "number": "230",
            "key": "ENGIN 230",
            "title": "Introduction to Circuit Analysis",
            "min_units": 4.0,
            "max_units": 4.0,
            "notes": []
        },
        {
            "subject": "Mathematics",
            "prefix": "MATH",
            "number": "200",
            "key": "MATH 200",
            "title": "Introduction to Linear Algebra",
            "min_units": 4.0,
            "max_units": 4.0,
            "notes": []
        }
    ],
    "notes": []
}
```

</details>

| Key           | Type   | Description                                                                         |
|---------------|--------|-------------------------------------------------------------------------------------|
| `type`        | String | The type of sending articulation.                                                   |
| `conjunction` | String | The conjunction separating each item. `AND`/`OR`/`null`                             |
| `items`       | Array  | Array of sending courses                                                            |
| `notes`       | Array  | Notes at the Set level (must complete at same institution, preferred courses, etc.) |


If there is only one course in the Set, `conjunction` will be `null`.

## Group Articulation
Group articulations are articulations containing multiple Sets. One or more Sets contained in the Group
will have more than one course.

<details>
<summary>Sample</summary>

```
{
    "type": "GROUP",
    "conjunctions": [
        "OR"
    ],
    "items": [
        {
            "type": "SET",
            "conjunction": null,
            "items": [
                {
                    "subject": "Computer Science",
                    "prefix": "COMSC",
                    "number": "140",
                    "key": "COMSC 140",
                    "title": "Python Programming",
                    "min_units": 3.0,
                    "max_units": 3.0,
                    "notes": [
                        "Must complete an additional university course after transfer to satisfy this requirement"
                    ]
                }
            ],
            "notes": []
        },
        {
            "type": "SET",
            "conjunction": "AND",
            "items": [
                {
                    "subject": "Computer Science",
                    "prefix": "COMSC",
                    "number": "240",
                    "key": "COMSC 240",
                    "title": "Advanced Python Programming",
                    "min_units": 3.0,
                    "max_units": 3.0,
                    "notes": []
                },
                {
                    "subject": "Mathematics",
                    "prefix": "MATH",
                    "number": "192",
                    "key": "MATH 192",
                    "title": "Analytic Geometry and Calculus I",
                    "min_units": 5.0,
                    "max_units": 5.0,
                    "notes": [
                        "Must complete an additional university course after transfer to satisfy this requirement"
                    ]
                }
            ],
            "notes": []
        }
    ],
    "notes": []
}
```

</details>

| Key            | Type   | Description                                                                           |
|----------------|--------|---------------------------------------------------------------------------------------|
| `type`         | String | The type of sending articulation.                                                     |
| `conjunctions` | Array  | The conjunctions separating each item. `AND`/`OR`                                     |
| `items`        | Array  | Array of Sets                                                                         |
| `notes`        | Array  | Notes at the Group level (must complete at same institution, preferred courses, etc.) |

Please note that Groups have a `conjunctions` **array** rather than the single `conjunction` that Sets have.
Conjunctions in Sets are always either `AND` or `OR`, but conjunctions within Groups can differ.

For example, see the agreement between Cal Poly SLO and Palomar College for MATH, particularly
SLO's MATH 118 AND MATH 119 series articulation:

<details>
<summary>The articulation in question</summary>

```
{
    "type": "GROUP",
    "conjunctions": [
        "AND",
        "OR"
    ],
    "items": [
        {
            "type": "SET",
            "conjunction": "OR",
            "items": [
                {
                    "subject": "Mathematics",
                    "prefix": "MATH",
                    "number": "110",
                    "key": "MATH 110",
                    "title": "College Algebra",
                    "min_units": 4.0,
                    "max_units": 4.0,
                    "notes": []
                },
                {
                    "subject": "Mathematics",
                    "prefix": "MATH",
                    "number": "110E",
                    "key": "MATH 110E",
                    "title": "College Algebra Enhanced",
                    "min_units": 4.0,
                    "max_units": 4.0,
                    "notes": []
                }
            ],
            "notes": []
        },
        {
            "type": "SET",
            "conjunction": "OR",
            "items": [
                {
                    "subject": "Mathematics",
                    "prefix": "MATH",
                    "number": "115",
                    "key": "MATH 115",
                    "title": "Trigonometry",
                    "min_units": 3.0,
                    "max_units": 3.0,
                    "notes": []
                },
                {
                    "subject": "Mathematics",
                    "prefix": "MATH",
                    "number": "115E",
                    "key": "MATH 115E",
                    "title": "Trigonometry Enhanced",
                    "min_units": 3.0,
                    "max_units": 3.0,
                    "notes": []
                }
            ],
            "notes": []
        },
        {
            "type": "SET",
            "conjunction": null,
            "items": [
                {
                    "subject": "Mathematics",
                    "prefix": "MATH",
                    "number": "135",
                    "key": "MATH 135",
                    "title": "Precalculus Mathematics",
                    "min_units": 5.0,
                    "max_units": 5.0,
                    "notes": []
                }
            ],
            "notes": []
        }
    ],
    "notes": []
}
```

</details>

Each conjunction in the `conjunctions` array corresponds by index to the position between each Set in the `items` array.

## Full Articulation

<details>
<summary>Sample</summary>

```
{
    "sending_name": "Chabot College",
    "sending_articulation": {
        "type": "SET",
        "conjunction": null,
        "items": [
            {
                "subject": "Engineering",
                "prefix": "ENGR",
                "number": "16",
                "key": "ENGR 16",
                "title": "Designing Information Devices and Systems 1",
                "notes": [
                    "Must complete an additional university course after transfer to satisfy this requirement"
                ],
                "min_units": 4.0,
                "max_units": 4.0
            }
        ],
        "notes": []
    }
}
```

</details>

| Key                    | Type                 | Description                                           |
|------------------------|----------------------|-------------------------------------------------------|
| `sending_name`         | String               | Name of the sending college                           |
| `sending_articulation` | Sending Articulation | The sending articulation, either of type Set or Group |

This full articulation is one element in the `articulations` array of a receiving item.