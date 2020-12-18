# JSON Basics
JSON stands for “Javascript Object Notation”. It is a way to structure data--in our case, the configuration of a form. The JSON structure surrounds objects with curly braces: {}, and consists of key/value pairs, where the values can be JSON as well. Here’s a simple survey configuration:
```
{
 "title": "A Sample Form",
 "pages": [
  {
   "name": "page1",
   "elements": [
    {
     "type": "checkbox",
     "name": "question_1",
     "title": "The First Question",
     "choices": [
      {
       "value": "option_1",
       "text": "First Option"
      },
      {
       "value": "option_2",
       "text": "Second Option"
      },
      {
       "value": "option_3",
       "text": "Third Option"
      }
     ]
    }
   ],
   "title": "Page 1",
   "description": "The first page"
  }
 ]
}
```
The curly braces surround the entire object. The `title` key is a property for the entire form, so it is inside the first set of curly braces. The value for `pages` is a list (indicated by `[ ]` at the start and end) of pages, which are themselves objects. Each key/value pair in a list or object is separated by a `,`. 

# Useful survey snippets
Here are a few snippets that may be useful to copy and paste when creating or converting a survey.

## Set up values 1-7 on for a matrix question
In the [survey creator](https://surveyjs.io/create-survey) you can use the `Fast Entry` section on a matrix question and copy/paste the following:
```
1|1
2|2
3|3
4|4
5|5
6|6
7|7
```
## Add a header describing a matrix question 

If you want to have a header for a matrix question that looks like the following:

![image of 1-7 scale options](https://user-images.githubusercontent.com/33666587/102643849-bcf11680-4114-11eb-93a4-fc3e35d48f63.png)

Copy/paste the HTML below into a HTML element in SurveyJS (with updated text that you want under each set of numbers):

```
<table
  style="
    width: 100%;
    border: 1px solid black;
    margin-left: auto;
    margin-right: auto;
  "
  cellpadding="1px"
>
  <caption>
     
  </caption>
  <tbody>
    <tr>
      <td
        style="
          width: 13%;
          padding-top: 3px;
          text-align: center;
          vertical-align: top;
        "
      >
        <span style="font-size: 13.3333px"><strong>N/A</strong></span>
      </td>
      \n
      <td
        style="
          width: 23%;
          padding-top: 3px;
          text-align: center;
          vertical-align: top;
        "
      >
        <strong
          ><span style="font-size: 10pt"
            >1<span style="color: #ffffff">----</span>2</span
          ></strong
        >
      </td>
      <td style="width: 24.7981%; text-align: center; vertical-align: top">
        <strong
          ><span style="font-size: 10pt"
            >3<span style="color: #ffffff">----</span>4<span
              style="color: #ffffff"
              >----</span
            >5</span
          ></strong
        >
      </td>
      <td style="width: 20.2019%; text-align: center; vertical-align: top">
        <strong
          ><span style="font-size: 10pt"
            >6<span style="color: #ffffff">----</span>7</span
          ></strong
        >
      </td>
    </tr>
    <tr>
      <td style="width: 13%; text-align: center; vertical-align: middle">
        <span style="font-size: 10pt">Irrelevant</span>
      </td>
      <td style="width: 23%; text-align: center; vertical-align: middle">
        <span style="font-size: 10pt"
          ><strong>Not true of me now</strong><br /><em
            > not well prepared, need more development</em
          ><br
        /></span>
      </td>
      <td style="width: 24.7981%; text-align: center; vertical-align: middle">
        <span style="font-size: 10pt"
          ><strong>Somewhat true of me now</strong><br /><em
            >somewhat prepared, in process developing</em
          ></span
        >
      </td>
      <td style="width: 20.2019%; text-align: center; vertical-align: middle">
        <span style="font-size: 10pt"
          ><strong>Very true of me now</strong><br /><em
            >well prepared, current strengths</em
          ><br
        /></span>
      </td>
    </tr>
  </tbody>
</table>
```