This page describes how to provide LaTeX templates to the Open LaTeX Studio.

# Saving your templates

When you are satisfied with your .tex file or if you see something you want to use from the Internet, just simply save the .tex file to the following directory:

`Open-LaTeX-Studio/OpenLaTeXStudio/Editor/src/main/resources/openlatexstudio/templates`

NOTE: **Please always obtain authors permission** before adding a new LaTeX template to the code base, in case the template does not belong to you.

# Modifying the templates.xml file

When creating a new template, metadata about the file must be also added to template.xml located in:

`Open-LaTeX-Studio/OpenLaTeXStudio/Editor/src/main/resources/openlatexstudio/template.xml`

Metadata includes things such as the title, description, filename, and source in which you obtained the file from. Here is an example:

    <template>
        <name>General Purpose Assignment</name>
        <filename>assignment_1.tex</filename>
        <description>This template is suitable for assignments/homework that are given in a clear structured order with multiple questions. Each question can be given a custom name and consists of the question text followed by the answer in a frame. Sections within each question (e.g. 1(a), 1(b), etc) are also permissible in the same format.</description>
        <source>http://www.latextemplates.com/template/structured-general-purpose-assignment</source>
    </template>