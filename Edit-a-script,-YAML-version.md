## About
We are using [The Yaml structure](https://yaml.org/) to simplify the way we describe the conversation between our bot and the user. This page will describe the main principles and snippets, which are tools for doing so. Once you are done editing, just run `../yaml_to_json.py <script YAML path>` and look for your `script.json`

## Script and general definitions

### Define the file as a Bot script:
The first thing to do in a bot script file is to define it as such:
```
- description: תסריט צד מוקדנ/ית 
  name: מוקדנ/ית
  snippets:
```

* `description:` <script-description, free text>    
provide a general description for human users to understand the context of the upcoming snippets
* `name:` <script-name, free text>
provide a short name for the upcoming script
* `snippets:`
this command signifies that the upcoming snippets are part of the general script we are defining. 

### Comments to differentiate parts for the human editors
It is hard to understand what is going on in a thread. For that, we should add comments and headers to explain to future readers what is happening in the upcoming lines. Our bot engine will jump over these lines.
```
### Part A
<blah blah blah...>
### Part B
<blah2 blah2 blah2...>
```

## Snippets & Steps

### Define a block
Each block has a name and a list of steps. <br>
*Note:* The first block we must define in a bot thread needs to be named 'default'. 
```
  - name: default
    steps:
    - <step1>
    - <step2>
    - <step3>
```
* `name:` <block name, free text>
block name should be descriptive. It has two usages: 
1. For human/editor reading and understanding what is going on.
2. For jumping between/over snippets, see `goto` below.

* `steps:` 
steps are a list of pre-defined commands (see below), but should also be related as inner-blocks - a block inside a snippet. This way we can define (and understand) the expected flow inside and in between different parts.
Each step will appear in a new line, with a similar indentation to its siblings' steps. 
The bot will run from the top block to the bottom unless it meets a `goto` command (see below).

## Commands and Methods
### say
* `- say: <free text>`<br>
Show a message to the user

### goto
* `- goto: <block-name>`<br>
Jump to a named block. After running the block (as long as there is no other `goto`) jump back to the referring point.
*Note:* To stop the script after running a block, use `goto: complete`.

### wait and variable 
* `- wait: <follow-up steps`<br>
`wait` is the command to hold the script until we get a user's input. 
`variable` is a parameter to define how to call (and maybe later rewrite) the user's response.


There are three main usages for this method:

#### 1. short strings input
```
- wait:
   - variable: <variable_name>
```
Wait for user free text input, and save into the variable name provided in the `variable` parameter.
* `variable:` <variable name>
the variable name, where the submitted value will be saved and can be recalled or overwritten later.
The default input for the wait is a short, one line, string - which means it is submitted once the user clicks the submit button or the Enter key.

#### 2. long strings input
To define a long string input (i.e. enable the user to press Enter for a new line, without submitting the string) use the `long` parameter:
```
          - wait:
              long: true
              variable: allIceCreamTypes
```

#### wait parameters: validation & placeholder:

```
 - wait:
       variable: whatsapp
       placeholder: 05x-xxx-yyyy
       validation: '[-.0-9()/+]{9,16}'
```

* `placeholder: <string>` is a way to guide the user about the expected input.

* `validation: <Regex>`
`validation` is a `wait` parameter, intended to prevent user from submitting unauthorized values, using [a Regex](https://regexr.com/).


#### 3. predefined options selection
```
-wait:
   - options:
      - option_1: <blah blah>
      - option_2: <blah blah>
      - option_3: <blah blah>
   - variable: <variable_name>

```
Wait for user selection input, and save into the variable name provided in the `variable` parameter.
See more about the `options` parameter below.

The fun part is that each option can also have a `steps` parameter with a list of steps to execute (recursively):

```
    - say: Are you sure you are not Batman?
    - wait:
        options:
        - show: yes
          steps:
          - say: In this case, you must be some other super hero, please tell us about yourself:
          - wait:
              long: true
              variable: superHeroBiography
       - show: no
         steps:
         - say: Wait, so you are Batman?

```

### variables naming
Variable names can be built of letter, numbers, and underscores. 
We have two types of variable names:
1. constant variables names: these will consist record values, retrieved from the saved record on the database (i.e a variable named `offender` will consist by default the value of `record.offender`). *Notice:* the system automatically synchronizes with the database, which means that once the constant variable value is updated, it is automatically saved in the database as well.
2. temporary variables names: these are names for variables we are using for logical checks and do not expect to be saved on the database. It is a good idea to signify them by adding an underscore (for example `_temporaryVarName`).


### options
options are `wait` (see above) parameter. It consists of a list of options the user will be asked to choose between:
```
   options:
   - show: wants icecream
     value: yes
   - show: doesn't want ice cream
     value: no
  variable: icecream_or_not
```
* `- show:` <free text>
the option's button label, the text the user will see and click
* `- value:` <free text>
the value to be submitted if the user chooses/clicks the option
* `variable:` <variable name>
the variable name, where the submitted value will be saved and can be recalled or overwritten later.

### do
`do` is our way to run a command and saves the output in a variable. 

### cmd
`cmd` is a `do` parameter, used to run a command. It is basically just a fancy way to say we want to run a function that has been built the code level. 
```
     -do:
        cmd: canElephantTalk
        params:
        - record
        variable: elephant_talk
```
* `cmd:` <function name>
To understand the function and its required parameters, check the code documentation. `params:` is our way to feed in required parameters. `record` is a default parameter for functions that related to the active report and it will be converted to the DB record. all other parameters will be passed to the function as-is as strings.

*Notice*: For technical reasons, it is always better to manifest outputs (i.e. displaying messages or info cards) through the YAML file instead of a code-level function, which should be your last resort, and be focused on logical operations as only, as much as possible.

Currently, these are the available commands (you can find them all in the `subscription` section on the [chatbox.components.ts](https://github.com/hasadna/reportit-agent/blob/master/src/app/chatbox/chatbox.component.ts)):
1. `showInfoCard`: Retrieve an info card from the database the content ot the user. Parameters: Infocard slug.
1. `addTask`: Add a task, based on a task template from the DB, to the current report tasks list. Parameters: task template slug. Parameters: `record`, task template slug.
1. `countFiles`: return a number, representing the number of files that have been uploaded to the DB for this report. Parameters: `record`.
1. `saveUser`: saves the record. Parameters: `record`.
1. `restartConversation`: start over the bot chat. No Parameters.
1. `uploader`: upload a new file for the active report. Parameters: `record`, key, `uploader`):
`key` is an integer, or null (to upload to the first empty slot.
1. `checkOnlyEmail`: checks whether the user submitted just an email address as a method of communication. Output: true/false.
1. `getOffender`: returns the `offender` field value for the DB. Parameters: `record`. 
1. `getOffenderOrganizationCategory`: returns the `offender_organization_category` value of the current report from the DB. Parameters: `record`.
1. `addMunicipalReaction`: adds a textual description to the `event_description` field (without deleting existing content). Parameters: `record`.
1. `combinedEventDescription`: asks the user for more details and add them to the existing values of the `event_description` field in the database. Parameters: `record`.
1. `combinedPoliceEventDescription`: display unique follow up questions to the users and update the `event_description` field in the database following a specific logic. Parameters: `record`.
1. `getComplaintType`: returns the `complaint_type` of the current report from the DB. Parameters: `record`.
1. `getGuardCompany`: returns the `offender_organization` of the current report, assuming the `offender` value is `מאבטח/ת`, from the DB. Parameters: `record`.
1. `checkOfficeRepresetativeRelevancy`: a special function for security guard scenario, that checks by a predefined logic whether the relevant governmental office has a contact person dealing with these kinds of reports. If does, the bot will ask the agent wether the users want to contact the official. Parameters: `record`.
1. `checkSpecificGuardComplain`: asks the user whether they want to send the report about a guard to a relevant department in the police. Parameters: `record`.
1.  `selectGovOrgs`: Iterates over all the governmental organizations in the DB, checks for each organization if it is relevant for the current report, and if it is, shows info card and asks whether the user would like to add a task to contact the organization. Parameters: `record`.
1. `selectNGO`:  Iterates over all the non-governmental organizations in the DB, checks for each organization if it is relevant for the current report, and if it is, shows info card and asks whether the user would like to add a task to contact the organization. Parameters: `record`.


### switch
a switch is used to split the thread based on a variable value. We can use it as a thread router whenever we have an available variable/value and a list of cases.
Also, be careful of the indentation.
```
    - switch:
        arg: age
        cases:
        - default: true
          steps:
          - say: 'I have no recommendation for your age'
        - match: 5
          steps:
          - say: 'you should watch cartoons`
        - match: 15
          steps:
          - say: 'you should watch scary movies'
        - match: 45
          steps:
          - say: 'you should watch romantic comedy''
```
* `switch:` define the beginning of a switch block
* `arg`: <variable name> what is the argument to check the cases against
* `cases:`<list of relevant cases>.
start with a `default` scenario, which will run if none of the other cases are relevant
* `match:` <value> in case the this is the variable value, run the following block. 
* `pattern`: Apart from `match`, you can also use `pattern`, which does regular expression matching on the provided value (for example ``pattern: (yes)|(absolutely)``)
