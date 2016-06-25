# Creating and saving your template

This page describes how to create templates of your own and save them. It will provide instruction on the location in which to save and the .xml file in which you have to modify.

# Saving your templates

When you are satisfied with your .tex file or if you see something you want to use from the internet, just simply save the .tex file to the following directory:

			Open-LaTeX-Studio/OpenLaTeXStudio/Editor/src/main/resources/openlatexstudio/templates

# Modifying the templates.xml file

When creating a new template, metadata about the file must also be added to template.xml located in the directory:

                        Open-LaTeX-Studio/OpenLaTeXStudio/Editor/src/main/resources/openlatexstudio

Metadata includes things such as the title, description, filename, and source in which you obtained the file from. Here is an example:

        <template>
            <name>General Purpose Assignment</name>
            <filename>assignment_1.tex</filename>
            <description>This template is suitable for assignments/homework that are given in a clear structured order with multiple questions. Each question can be given a custom name and consists of the question text followed by the answer in a frame. Sections within each question (e.g. 1(a), 1(b), etc) are also permissible in the same format.</description>
            <source>http://www.latextemplates.com/template/structured-general-purpose-assignment</source>
        </template>

If you do not have information regarding a specific tag, for example the source of the template, then just leave out the source tags.