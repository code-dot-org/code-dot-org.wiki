# Feedback Strings

- <a href="#overview">Overview</a>
- <a href="#preparing">Preparing New Feedback Strings</a>
- <a href="#adding">Adding **New** Feedback Strings</a>
- <a href="#updating">Updating / Revising **Existing** Feedback Strings</a>
- <a href="#blocks">Tangent: Adding XML Blocks To Feedback Strings</a>

## <a name="overview">Overview</a>

**Feedback Strings** are the pieces of feedback a student sees when they fail a level

![feedback-string](https://user-images.githubusercontent.com/68714964/200982183-3ee2b203-c99b-4f26-8d0e-982e04eb7dfc.gif)

These feedback strings appear in the same window as the level instructions and authored hints, both of which can be edited on the level edit page. However: **Feedback strings cannot be added or edited from the level edit page!** 

![image](https://user-images.githubusercontent.com/68714964/200982439-8fb2bddf-3618-4363-818a-447d198b75f1.png)

Instead, they are kept in a separate file here: [en_us.json](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/i18n/spritelab/en_us.json). This is because many feedback strings are translated into different languages ([example here](https://github.com/code-dot-org/code-dot-org/blob/staging/apps/i18n/spritelab/fr_fr.json)). In order to change or update these strings, there's a special process to go through (more on that later).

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

![feedback-string-progressionv2](https://user-images.githubusercontent.com/68714964/200983487-fc102a7c-0a81-4966-9d3e-2f124faf43f6.gif)

(^ that gif may take a bit to load)

As you develop levels in Sprite Lab, it can be useful to prepare potential feedback strings as you're developing levels even if you're not writing validation code yet. Then eventually, you'll need to ask our engineering team for help updating these feedback strings for students. And then as you get feedback on levels or discover typos, you may need to update or revise existing feedback strings. The rest of this article breaks this process into the following steps:

- Preparing New Feedback Strings
- Adding **New** Feedback Strings
- Updating / Revising **Existing** Feedback Strings

## <a name="preparing">Preparing New Feedback Strings</a>

**Key Resource:** [Validation Strings Interactive Spreadsheet](https://docs.google.com/spreadsheets/d/1qnCtzg5lxfyFt7-vuUy_UYMhs-f96wxM6A-Vxj3L8n4/edit#gid=0)

As you're developing levels or writing validation code, you can use the spreadsheet above to stage your updates.

- Create a new tab at the bottom for the lesson/module you're revising
- Add a row for each feedback string `{key: value}` pair you want to add

![image](https://user-images.githubusercontent.com/68714964/200983688-b1d81a11-2c99-4ee0-a861-583373d2a213.png)

As you're writing validation code, include the feedback string as you write your levels.
- Technically the feedback string won't appear until the next step, but for now you're future-proofing your levels: once the feedback string is updated, all of your levels will magically include it in their feedback
- This also means **you shouldn't change the key of a feedback string once it's in a level!**

**Summary:** By this point...
- Your feedback strings are in their own tab in the spreadsheet
- The keys for your feedback strings are in levels, but the feedback strings don't actually appear yet.

## <a name="adding">Adding **New** Feedback Strings</a>

**Prerequisite:** You need to have a Github account and you need to be added as a contributor to the code-dot-org Github repository. As of writing this, Jessica K is the person who handles this - you can ping her and ask her to set you up with the same permissions as the other curriculum writers. **Make sure your account has your name in the profile somewhere so engineers know that the account is associated with someone at Code.org**.

- If you end up creating a GitHub account: make sure you enable two-factor authentication for it

Follow these steps to add **new** feedback strings. If you need to update / revise feedback strings: try to keep that separate from adding new ones, and see the next section instead.
- **[Part 1: Exporting Validation Strings](https://app.tango.us/app/workflow/Exporting-Validation-Strings-7ea8447733de4291914a17b321856026)**
- **[Part 2: Creating the Update Request](https://app.tango.us/app/workflow/Creating-the-Update-Request-7a85991ff25048a2894ca715846bb57f)**

By now, you should have a new "Pull Request" (PR) and the URL for the GitHub website should look like `https://github.com/code-dot-org/code-dot-org/pull/#####`, where `#####` is a number.

When you first create this PR, there's a section for 'continuous integration'

![image](https://user-images.githubusercontent.com/68714964/200983741-e51b0fdb-72a2-4690-a95a-0ac4b2f2d47e.png)

Check back at this URL in ~2 hours and see if the `continuous-integration` section has finished running:

![image](https://user-images.githubusercontent.com/68714964/200984003-ef5ef15b-aed5-4f76-bd8c-64c77e511bea.png)

Once it's finished and passed: post in #student-learning and ask someone to review your PR

![image](https://user-images.githubusercontent.com/68714964/200971658-1ea3c13a-4561-4a19-a154-dec5aeb33819.png)

Once it's reviewed and the PR has all green checks: **follow up in #student-learning and ask someone to merge the PR**. Only an engineer can merge these changes - otherwise, they'll just sit waiting in a "draft" stage.

Once it's merged, it will get deployed on the following day. You can verify if a feedback string is available to students by using this [Feedback String Preview Widget](https://levelbuilder-studio.code.org/levels/32953)

**But wait** - it's possible someone will give you feedback on the strings / catch typos / etc

![image](https://user-images.githubusercontent.com/68714964/200979604-7cda9122-4e69-486c-906a-c6726617ff01.png)

If that happens: don't worry about fixing it in the PR. Instead, make a note of it and prepare to resolve it in the next section

## <a name="updating">Updating / Revising **Existing** Feedback Strings</a>

**Prerequisite:** You need to have a Github account and you need to be added as a contributor to the code-dot-org Github repository. As of writing this, Jessie K is the person who handles this - you can ping her and ask her to set you up with the same permissions as the other curriculum writers.
- If you end up creating a GitHub account: make sure you enable two-factor authentication for it

**Prerequisite:** Review the steps above, since this section is very similar

To update feedback strings:
- Follow the steps in **[Part 1: Exporting Validation Strings](https://app.tango.us/app/workflow/Exporting-Validation-Strings-7ea8447733de4291914a17b321856026)** to import the existing feedback strings (Steps 1-3)
- Once the existing strings are imported: update any of the feedback strings directly in this sheet
![image](https://user-images.githubusercontent.com/68714964/200980214-4664f42f-994b-4374-8eaa-5ebd70301559.png)
- Export the feedback strings using Steps 11-14 in **[Part 1: Exporting Validation Strings](https://app.tango.us/app/workflow/Exporting-Validation-Strings-7ea8447733de4291914a17b321856026)**
- Do all of **[Part 2: Creating the Update Request](https://app.tango.us/app/workflow/Creating-the-Update-Request-7a85991ff25048a2894ca715846bb57f)** as written. If you can, in Step 12 when describing the Pull Request: indicate that these should only be changes/updates to existing strings
- Continue the same process as above to ensure the strings are given feedback and merged

Once it's merged, it will get deployed on the following day. You can verify if a feedback string is available to students by using this [Feedback String Preview Widget](https://levelbuilder-studio.code.org/levels/32953)

## <a name="blocks">Tangent: Adding XML Blocks To Feedback Strings</a>

Feedback strings can contain XML blocks as well. In the [Validation Strings Interactive Spreadsheet](https://docs.google.com/spreadsheets/d/1qnCtzg5lxfyFt7-vuUy_UYMhs-f96wxM6A-Vxj3L8n4/edit#gid=0), they can appear expanded (yellow) or inline (green):

![image](https://user-images.githubusercontent.com/68714964/200981220-8f54ef4b-bd21-4ae2-be69-1b26d82fd336.png)

Getting the XML incorrect can lead to an awkward experience for students, so it's a good idea to test the XML first. Here's a way to do that:

1) Create the block(s) you want to use in an empty levelbuilder level, then highlight it

![image](https://user-images.githubusercontent.com/68714964/201197416-8303955e-bfbb-40bf-80b9-adb18dea6e3f.png)

2) In the Extra Links menu, select "Copy Selected Block to Clipboard"

![image](https://user-images.githubusercontent.com/68714964/201197519-e79ac290-55aa-4571-b228-b0d8962c4d20.png)

3) Go to edit the level you're in and find the Authored Hints section. Type `<xml></xml>` into the box.

![image](https://user-images.githubusercontent.com/68714964/201197638-2b3fd42b-ccb3-4ae8-9af0-13600033956f.png)

4) Paste the code you copied from the level in-between the `<xml></xml>` tags

![image](https://user-images.githubusercontent.com/68714964/201197742-4eb268eb-c5b2-4f7e-8bb2-b4280b2d9f35.png)

5) Scroll down to Authored Hints JSON. Copy the `"hint_markdown"` value EXCEPT the starting and ending quotes

![image](https://user-images.githubusercontent.com/68714964/201198031-aa76026d-d6bd-4ee3-a5c8-bc3966314059.png)

6) Go to the Feedback String spreadsheet and paste it into the feedback string you want to use.



