# Feedback Strings

- <a href="#overview">Overview</a>
- <a href="#preparing">Preparing New Feedback Strings</a>
- <a href="#adding">Adding **New** Feedback Strings</a>
- <a href="#updating">Updating / Revising **Existing** Feedback Strings</a>
- <a href="#blocks">Tangent: Adding XML Blocks To Feedback Strings</a>

## <a name="overview">Overview</a>

**Feedback Strings** are the pieces of feedback a student sees when they fail a level

_gif of failing level + feedback string_

These feedback strings appear in the same window as the level instructions and authored hints, which can be edited on the level edit page.

_image of where to edit those_

However: **Feedback strings cannot be added or edited from the level edit page!** Instead, they are kept in a separate file here: [en_us.json](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/i18n/spritelab/en_us.json). This is because many feedback strings are translated into different languages ([example here](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/i18n/spritelab/fr_fr.json)). In order to change or update these strings, there's a special process to go through (more on that later).

These feedback strings are set up as an object with a `{key: value}` relationship.

```javascript
{
  "addAdditionalPrompts": "Your program didn't create enough prompts."
}
```

  - The `key` is also a string which is a shorthand identifier for each feedback string. **These need to be unique!**
    - In the example above, `addAdditionalPrompts` is the key
  - The `value` is what's actually displayed to students.
    - In the example above, `"Your program didn't create enough prompts."` is the value (and what is displayed to students)

To add a feedback string to your level, you first need to add some validation code ([click here for an overview of validation in Sprite Lab](https://github.com/code-dot-org/code-dot-org/wiki/SpriteLab-Validation-Overview)). At the end of your `addCriteria()` function, you tell it the feedback string `key` that you want to use. Then the level will find that key and use it when a student fails the level. If the key doesn't exist, a generic "Something's wrong with your code!" feedback message will appear.

_Gif showing validation code, then feedback string file, then level with validation string appearing_

As you develop levels in Sprite Lab, it can be useful to prepare potential feedback strings as you're developing levels even if you're not writing validation code yet. Then eventually, you'll need to ask our engineering team for help updating these feedback strings for students. And then as you get feedback on levels or discover typos, you may need to update or revise existing feedback strings. The rest of this article breaks this process into the following steps:

- Preparing New Feedback Strings
- Adding **New** Feedback Strings
- Updating / Revising **Existing** Feedback Strings

## <a name="preparing">Preparing New Feedback Strings</a>

**Key Resource:** [Validation Strings Interactive Spreadsheet](https://docs.google.com/spreadsheets/d/1qnCtzg5lxfyFt7-vuUy_UYMhs-f96wxM6A-Vxj3L8n4/edit#gid=0)

As you're developing levels or writing validation code, you can use the spreadsheet above to stage your updates.

- Create a new tab at the bottom for the lesson/module you're revising
- Add a row for each feedback string `{key: value}` pair you want to add

_Screenshot with CSC modules_

As you're writing validation code, include the feedback string as you write your levels.
- Technically the feedback string won't appear until the next step, but for now you're future-proofing your levels: once the feedback string is updated, all of your levels will magically include it in their feedback
- This also means **you shouldn't change the key of a feedback string once it's in a level!**

**Summary:** By this point...
- Your feedback strings are in their own tab in the spreadsheet
- The keys for your feedback strings are in levels, but the feedback strings don't actually appear yet.

## <a name="adding">Adding **New** Feedback Strings</a>

**Prerequisite:** You need to have a Github account and you need to be added as a contributor to the code-dot-org Github repository. As of writing this, Jessie K is the person who handles this - you can ping her and ask her to set you up with the same permissions as the other curriculum writers.
- If you end up creating a GitHub account: make sure you enable two-factor authentication for it

Follow these steps to add **new** feedback strings. If you need to update / revise feedback strings: try to keep that separate from adding new ones, and see the next section instead.
- **[Part 1: Exporting Validation Strings](https://app.tango.us/app/workflow/Exporting-Validation-Strings-7ea8447733de4291914a17b321856026)**
- **[Part 2: Creating the Update Request](https://app.tango.us/app/workflow/Creating-the-Update-Request-7a85991ff25048a2894ca715846bb57f)**

By now, you should have a new "Pull Request" and the URL for the GitHub website should look like `https://github.com/code-dot-org/code-dot-org/pull/#####`, where `#####` is a number. At this point:

- Check back at this URL in 2 hours and see if the `continuous-integration` section has finished running

_image of continuous integration_

- Once it's finished and passed: post in #student-learning and ask someone to review and merge your PR

![image](https://user-images.githubusercontent.com/68714964/200971658-1ea3c13a-4561-4a19-a154-dec5aeb33819.png)

Once it's merged, it will get deployed on the following day.

## <a name="updating">Updating / Revising **Existing** Feedback Strings</a>


