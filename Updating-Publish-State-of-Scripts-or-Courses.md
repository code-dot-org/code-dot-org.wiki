# Content Settings

| Domain | Content Area | Description |
| -- | -- | -- |
| Curriculum | K-5 Curriculum | Content designed primarily for an elementary school audiencee.g. CSF, CSC K-5 |
|. | 6-8 Curriculum | Content designed primarily for middle school students, grades 6-8 e.g. CSD, AIML |
|. | 9-12 Curriculum | Content designed primarily for high school students, grades 9-12 e.g. CSA, CSP, Computer Vision |
|. | HOC | Content designed for Hour of Code campaign activities, regardless of the target audience |
| Professional Learning | K-5 self-paced pl | Standalone self-paced pl content for teaching elementary school curriculume.g. CS Basics self-paced PL |
|. | 6-8 self-paced pl | Standalone self-paced pl content for teaching middle school curriculume.g. CSD sel-fpaced PL |
|. | 9-12 self-paced pl | Standalone self-paced pl content for teaching high school curriculume.g. Foundations of CS self-paced PL, CSP self-paced PL, Gen AI self-paced PL |
|. | Skills-focused self-paced pl | Standalone self-paced pl content for enhancing teaching practicese.g. AI for teachers self-paced pl |
|. | PL workshop activities | Content designed to support PL facilitator-led workshop activitiese.g. PD workshop activities CSA |
| N/A | Other (or null) | Content that is not meant for student or teacher engagement, should not be countede.g. ‘all the things’ |

# Code.org Initiative
Set of scripts/courses grouped by flagship course or curriculum category. Each script should be categorized into one initiative.
To add new initiatives, consult with your PM and RED. RED will work with Engineering to add new ones.

**Curriculum Initiatives:**
- CSF
- CSD
- CSP
- CSA
- CSC K-5
- CSC 6-8
- CSC 9-12
- Foundations of CS
- Foundations of Programming
- K-5 Special topics*
- 6-8 Special topics*
- 9-12 Special topics*
- HOC

* Special topics:  Content that is not part of a flagship course e.g. Computer Vision

**Professional Learning Initiatives:**

- PD Workshop Activity CSD 
- PD Workshop Activity CSP 
- PD Workshop Activity CSA
- CSF self paced pl
- CS Basics selfpaced pl
- CSD self paced pl
- CSP self paced pl
- CSC self paced pl
- Foundations of CS selfpaced pl
- AI for teachers selfpaced pl
- K-5 Special topics curriculum selfpaced pl
- 6-8 Special topics curriculum selfpaced pl 
- 9-12 Special topics curriculum selfpaced pl
- Pedagogy special topics selfpaced pl

# Topic Tags:
Labels to define curriculum focused on specific topics across grade bands.
One script or course can be tagged with more than one label, or not at all. 

**Topic Tags:**
- AI
- Maker
- MusicLab
- Data Science

# [Data in the weeds] What Gets Counted?

**Curriculum** - Activity on scripts set with:
- Participant audience = ‘student’
- Code.org Initiative != ‘Other’

**Self Paced PL** - Activity on scripts set with:
- Participant audience = ‘teacher’
- Instruction type = ‘self paced’
- Code.org Initiative != ‘Other’

# What's the Process for Creating New Scripts?
1) Draft 
  - Script name
  - Initiative
  - Content area
  - Tag(s)
  - Participant audience
2) Review with your PM
3) Create in levelbuilder
4) Check in the [course structure dashboard](https://us-east-1.online.tableau.com/t/codeorg/views/CourseStructure/ListofScripts) (the dashboard will update the day after the script deployed)

## Script Naming

**From Natalia:**

Hi, this is a friendly reminder to name your scripts with the year at the end, hyphened after the number of the unit. This way we have a consistent method to identify the same scripts and units over time.
For example, all these are correct:
- csd4-2023
- csd3-2023
- coursed-2023
- coursee-2023
- self-paced-pl-csd-unit2-2-2023
- self-paced-pl-csd-unit2-2-2023

**Please avoid adding anything after the year. This will make your data easier to pull and interpret. Thanks!!**

Note: for Self-Paced PL scripts, here are examples of naming conventions that are good to follow:

![image](https://github.com/code-dot-org/code-dot-org/assets/68714964/406aa15c-9d41-47f3-9974-f03b60170111)


## Script States

| **State** | **Description** |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **In-Development** | <p><strong>Why?</strong> Used for creating and iterating on new content. The unit is in “draft” and designed primarily for internal eyes.</p><p><strong>Visibility?</strong> Only levelbuilders can see this course. </p><p><strong>Curriculum Catalog?</strong> No - does not appear in Curriculum Catalog</p><p><strong>Editing?</strong> Levels and lessons can be added/moved/deleted freely</p><p><strong>Possible Next States:</strong> Any of the ones below</p>                                                                                                                                                                                                                                   |
| **Pilot**          | <p><strong>Why?</strong> For piloting curricula in specific classrooms.</p><p><strong>Visibility?</strong> A limited set of teachers who are in a pilot experiment can see and assign the course.</p><p><strong>Curriculum Catalog?</strong> No - does not appear in Curriculum Catalog</p><p><strong>Editing?</strong> Cannot add/remove/swap levels.</p><p><strong>Possible Next States:</strong> Sunsetting or Deprecated - pilot scripts cannot become stable</p>                                                                                                                                                                                                                                     |
| **Beta**           | <p><strong>Why?</strong> Allows public access without making it highly visible.</p><p><strong>Visibility?</strong> Anyone who has the link can view the course and make progress on it. It is not assignable by teachers yet.</p><p><strong>Curriculum Catalog?</strong> No - does not appear in Curriculum Catalog</p><p><strong>Editing?</strong> Cannot add/remove/swap levels</p><p><strong>Possible Next States:</strong> Any of the ones below, but cannot go backwards without an engineer</p>                                                                                                                                                                                                     |
| **Preview**        | <p><strong>Why?</strong> Allows public access and can be used by facilitators in PL workshops, but is not “launched” yet. Should be skipped if this is the first version of this course as it will have the same effect as stable without a previous version.</p><p><strong>Visibility?</strong> Anyone who has the link can view the course and make progress on it. Can be assigned by teachers and appears in version-year dropdowns.</p><p><strong>Curriculum Catalog?</strong> Yes - appears in Curriculum Catalog</p><p><strong>Editing?</strong> Cannot add/remove/swap levels</p><p><strong>Possible Next States:</strong> Any of the ones below, but cannot go backwards without an engineer</p> |
| **Stable**         | <p><strong>Why?</strong> A course that is not changing. If it is the most recent course in your language it will be the recommended course.</p><p><strong>Visibility?</strong> The default version of the course. Can be assigned by teachers.</p><p><strong>Curriculum Catalog?</strong> Yes - appears in Curriculum Catalog</p><p><strong>Editing?</strong> Cannot add/remove/swap levels</p><p><strong>Possible Next States:</strong> Any of the ones below, but cannot go backwards without an engineer</p>                                                                                                                                                                                           |
| **Sunsetting**     | A course that is in the process of being deprecated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Deprecated**     | <p>A course that has been deprecated.</p><p>For Deeper Learning Courses, deprecation prevents Peer Reviews conducted as part of this unit from being displayed in the admin-only Peer Review Dashboard.</p>        |
