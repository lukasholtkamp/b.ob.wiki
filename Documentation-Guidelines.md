# Coding Guidelines

* Write a good function description at the top

* Structure the Code in a logical flow
  * Not too many blank lines

* Use logical variable names
  * Use _ for separating words

* Explaining every major step by short comments

* Don't use global namespaces

* Avoid long functions
  * Keep it as simple as possible
  * Using acronyms for too long words is ok

# Formatting

We are using several formatting programs for the different languages. All of them are available in the Extensions of VS Code. The following steps guides you threw the Installation for each of them and the Setting for the automatically format on save.

## C++
* Open VS Code and go to the Extensions
* Search for `C/C++`
* Choose the first one in the List and click install

## Python
* Open VS Code and go to the Extensions
* Search for `Black Formatter` 
* Choose the first one in the List and click install

## Yaml and all other Languages
* Open VS Code and go to the Extensions
* Search for `Prettier - Code formatter` 
* Choose the first one in the List and click install

## Setting for Format on Save
* Open the Settings by pressing `Ctrl + ,`
* Search for `Editor: Format on Save`
  * Make sure that the option is checked
* Now, when you installed all formatter, each code will be formatting automatically when you save the file

# Hardware Documentation
  * Diagrams/Pictures of circuits
  * Explanation of which hardware is being used and links to documentation

# Developer Documentation
* Software Design Description (SDD)
  * Contains the software design and architecture

* Source Code Documentation
  * Comments in code which should be readable and comprehensible

* Feature guides
  * Description on how to run a given feature on the robot
  * Test script which shows feature working
  * For complex feature, flow diagrams and other diagrams should be used to break the problem down