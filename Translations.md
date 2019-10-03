The translations are managed on transifex

## 1. Set a language for translations

## 2. Translate the strings

(Make sure they're reviewed)

## 3. Deploy

Use the travis tasks for deploying translations:

- https://travis-ci.org/hasadna/reportit-agent   for agent side static ui strings
- https://travis-ci.org/hasadna/reportit-user    for user side static ui strings
- https://travis-ci.org/hasadna/reportit-scripts for the scripts

Simply click on 'restart' on the relevant task.