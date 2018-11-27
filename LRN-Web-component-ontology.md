A simple design language for expressing education concepts based on [web components](http://webcomponents.org) and [atomic design](http://atomicdesign.bradfrost.com/table-of-contents/).

# Guiding Principles
* Atomic Design. LRN focuses on the molecule and organism level
* Design is abstracted from Instruction
* Accessibility, elements should be to the highest degrees of accessibility
* Readability at a glance, elements should be able to be understood by looking at them
* Instruction will use Design & have a default method of visualization
* This should work for visually communicating a course on a completely static html page
* Stay at the molecule / organism level (instructionally). Example: Assignment, Term
* Simple naming convention to allow for more to be added easily
* 0 hierarchy connotation in tags (for example: lrn-assignment not lrn-instruction-assignment)
* Stick to stock webcomponents capabilities as much as possible when creating design components

# Guiding Questions
* How are we improving potential learning outcomes for learners?
* How are we making faculty lives easier?
* How are we making instructional designers' lives easier?
* Are we improving design, context, clarity, and accessibility of our resources with this decision?

# Who LRN is for
**Students** who want a cohesive visual experience across solutions

**Instructors** who want simple, readable HTML to express their teaching

**Instructional Designers** who want expressive HTML to help meet course objectives

**Developers** who want to build learning technologies to an open standard across design specifications

---
The LRN Ontology is broken down into four families:
## lrn
This is what people would add into an html field. It's the instructionally focused element, told to render a certain way. Examples would be readable by the lay-person such as `<lrn-assignment label="Assignment 1">` or
```
<lrn-lesson number="1" label="Introduction to Polymer" icon="myicon.png">
```
These elements have no connotation of design on their own and so each needs to utilize a lrndesign such as `design="card"` attribute in order to be presented to users.
## lrndesign
This is for the visual representation of an instructional concept (because instruction needs designed). This makes the instructional component visually make sense to end users. Examples of this would be things like `<lrndesign-card>` or `<lrndesign-imagegallery>`. lrndesign components COULD be used on their own to represent information though the preference is towards supplying visualization to items in an instructionally significant manner. For example, instead of an imagegallery, using a

```
<lrn-examples display="imagegallery">
{<img tags in here/>}
</lrn-examples>
```

in order to provide examples or highlight instructional resources in some manner.
lrndesign is also where we provide designed wrappers for html element architypes. For example, a `<blockquote>` tag has a matching `<lrndesign-blockquote>` tag which wraps and expands the utility of `<blockquote>`. This would then be implemented in a `<lrn-quote>` tag, abstracting the design options away from the significance of the tag semantically. This can get confusing when it comes to in page elements like aside, blockquote and p tags so having a consistent hueristic for defining and implementing them is critical.
## lrnsys
These elements are for providing systematic design integrations as well as reusable elements across other design components. These are things that aren't really designed to work on their own but to help inform the usage of other components. Examples of this would be a `<lrnsys-progress>` which could visualize data about progression or `<lrnsys-contextmenu>` which could provide a standard way of presenting contextual menu items. These are structural atoms that wouldn't be used on their own.
## lrnapp
These elements are for providing the tools to build an application for teaching and learning. It's things to build interface chrome and provide consistent ux patterns through visual elements. For example, `<lrnapp-fab-menu>` provides a floating action button with menu of items, a common designed element for interacting with systems in Material designed applications.
## hax
HAX is short for Headless Authoring eXperience. This is an initative on the part of LRN developers to make the web natively a platform for authoring instead of wrapping additional layers around editing and modifying the web via other systems. HAX is tangentially related to LRN because all `<lrn>` components will have support for HAX, paving the way for more solutions to use HAX on their own. By being headless, the authoring experience won't be tied to a single solution so we can improve the web as a whole.
## oer
OER is short for Open Educational Resources. It's a movement in education to make material free, open, and generally more accessible then it had been in the past. By encouraging instructors to produce educational materials in the open, others can learn beyond those paying for formalized education. The oer tag will be used to implement and mix the [OER Schema ontology](http://oerschema.org) into resources. The idea is to do so in such a way that end-users aren't aware they are tagging things with pedagogically significant metadata tags, but that they are building meaningful interfaces which happen to have this wired up already.

# lrn Learning Ontology

This is intended to give users a guide to understanding the hierarchy of LRN components, their use-cases, properties and relation to other elements.
## behaviors
https://github.com/LRNWebComponents/lrnsys-behaviors contains the behaviors that you can mix into elements. lrn elements are there to abstract instructional / learning connotations away from design. The lrn elements will all implement the design elements that make sense. For this reason, all lrn elements will implement the lrnsys-behaviors for DisplayBehaviors. Not a developer? Then don't worry about this part. Just know it helps standardize and speed up the implementation of new instructional components in a variety of designs and styles.

# 2 Drawing Examples visual treatment
Why important? Students really need to see a small handful of these, perhaps 3-5 at most at a given time.
Most often would be a small gallery in context, but would need to be flexible enough to be a single example if that is all we have.
Many were specified during authoring; alas, few came to be created. I will want some kind of component treatment for these in the fall (I will have examples from the summer pilot).
Frankly don't care/don't want these to "portal" into a larger gallery (little to no instructional value to that). All about specificity in context. File drawer might make good sense interface-wise.
Web component taxonomy thoughts: visual example.

# 3 Image of Required Tools and Supplies w/ associated text list
Why important? Most helpful when delineated at the assignment level (very specific subset). Bear in mind, these are non-majors for whom many supplies are quite unfamiliar (a picture is worth a thousand words, but a picture PLUS words is better yet)
That said, same item used for a whole module (three assignments, what you will need for the next two weeks of your life) or the whole course (orientation checklist)
Thus, this page component would be used 15 times (for assignments), 5 times (for modules), and 1 time for the course as a whole...21 times +  in ART 020 alone.

# 4 Minimum Time Required icon
Why important? important consideration for students to learn to take stock of. Simple clock icon with associated text would do it.
Just by having two colors (and maybe a larger and smaller version of the icon), I could signal what the assignment as a whole will require at a minimum, and then intersperse time required for major sub-portions
# 5 Questions to Consider panel
Visual call out of self-reflective questions not answered or submitted

# 6 Written Reflection panel
They write briefly for every assignment submission; minimally this should be a callout treatment within the page.

# 7 Book cover icon for readings
with two books in play in this course, it would be a nice touch to have an image of each
New edition, replace one file, voila. Not a big deal.

# 8 Written Source Citation page component
Just a page-bottom element; non-crucial, but begs for visual treatment to set it apart from other things.

## lrn-table
- an easy way to generate an accessible table so we can drop people messing with table tags
- data-source, title, description
- build on top of `<csv-render>` which is one of our tags that's more reusable
## lrn-activities
- a list of lrn-activity tags
- title (example: Required readings, steps to completion, etc)
- optional (optional boolean)
- url (optional, string, source to ajax load and template stamp lrn-activity tags)
- `<content>` made up of lrn-activity tags
## lrn-activity
- an individual activity to engage in
- title (example: Read chapter 1, Watch this video)
- url (optional, string, link to a place to engage in this activity)
- optional (optional boolean)

## lrn-lesson
- a container relating pages together
- title
- (multiple)lrn-competencies
- (multiple)lrn-page

## [lrn-page](https://github.com/LRNWebComponents/lrn-page)
- a page of instruction, simple wrapper element for quantification purposes

## [lrn-content](https://github.com/LRNWebComponents/lrn-content)
- a simple content element to indicate that this area is educational content. It's a wrapper that provides a title and then prints content so it's a useful way of offsetting material. This could be used just below lrn-page or multiple implementations of this in a single page to illustrate that there are multiple concepts / unique groupings of content.
- title
- `<content>` for body of everything

## lrn-material-list
- a list of multiple lrn-material to display them together
- title
- innerHTML (prior to presenting the materials needed)
- (multiple)lrn-material

## lrn-material
- a material needed to complete an objective in the course
- example: You will need a paint brush, toothpick, and slate to accomplish this
- title eg; Chalk
- details (optional) eg; Buy white and yellow chalk
- image (optional) eg; pieces of chalk
- icon (optional) eg; none
- url (optional) eg; link to university art supply vendor (others: go buy this book from ___ , go use codepen)

## [lrn-vocab](https://github.com/LRNWebComponents/lrn-vocab)
- vocabulary term
- term
- definition
- optional: know-source(multiple)

## lrn-lecture
- lecture, in place or reference to one in the real world
- title
- link (optional)
- duration (optional)
- date (optional)

## lrn-quote
- quotation from a source / person
- quote
- attribution

## [lrn-aside](https://github.com/LRNWebComponents/lrn-aside)
- additional / associated information
- label
- `<content>`

## lrn-procedures
- steps to complete something, listing of tasks to accomplish
- (multiple)lrn-procedure
- type (number,bullet,required, optional)
## lrn-procedure
- a single step to completion
- text
- icon (optional)
- required / optional flag (optional)

## lrn-objectives
- listing of instructional objectives
- (multiple)lrn-objective
- theme (light,dark,color, etc)
## lrn-objective
- a single instructional objective
- title
- lrn-competency (optional associated competency if gaining a skill here)
- icon (optional)
- description

## lrn-competency
- a new skill expressed to the learner
- title
- description
- (multiple) lrn-xapi

## lrn-examples
- a series of examples of work
- (multiple) lrn-example
## lrn-example
- example work
- a resource that is an example of work to demonstrate expectations / possibilities
- media element of some form (video, img, audio, text)

## lrn-math
- offset mathjax loaded item
- equation (mathjax markdown)

## lrn-code
- offset code block
- language
- theme (light/dark)
- code

## lrn-assignments
- a list of lrn-assignment
- (multiple)lrn-assignment
## [lrn-assignment](https://lrnwebcomponents.github.io/lrndesign-assignment/components/lrndesign-assignment/)
- an assignment of instruction
- title
- description
- due date (optional)
- {rest of OER ontology}

## lrn-roster
- a list of lrn-course-people
- lrn-course-person
## lrn-person
- someone associated to a course
- roles
- image
- icon
- first-name
- last-name

## lrn-course
- a sequence of course-objects
- title
- description
- instructor(lrn-person)
- machine_name
- number
- icon
- image
- colors
- (multiple)lrn-course-object

## lrn-course-object
- higher level grouping of materials in a course
- type (module,lesson,unit,etc)
- title
- icon
- image
- colors

## lrn-course-section
- organizational element for the offering of a course
- title
- dates
- term / semester (optional)
- lrn-course-person (instructor)

## lrn-knowledge-source
- Knowledge, references to knowledge source of some form
- url
- title

# lrnapp ontology
These elements are for providing the tools to build an application for teaching and learning. Specifically, they require a backend in order to make sense of them unless the lrn and lrndesign elements which typically don't.

## lrnapp-media-upload
- Provide a simple drag and drop upload widget with ability to present media in a form to save

## lrnapp-studio-submissions
- A listing of student work, visual in nature, that is presented in grid form
- support for commenting

## lrnapp-book
- A book / content player for presenting navigation of a hierarchy of content in a one page app

## [lrnapp-fab-menu](https://github.com/LRNWebComponents/lrnapp-fab-menu)
- provides a floating action button with menu of items
- a common designed element for interacting with systems in Material designed applications

# Design ontology
This is a listing of design components supported in lrn core. These are element agnostic and could be used as a stand alone with thier properties populated directly. These are all prefixed as lrn-design since this is the design side of the learning components. These names are draft and subject to change / enhancement.
## [lrndesign-abbreviation](https://github.com/LRNWebComponents/lrndesign-abbreviation/)
- A simple wrapper for an abbr tag to improve design flexibility
## [lrndesign-blockquote](https://github.com/LRNWebComponents/lrndesign-blockquote)
- A simple wrapper for blockquote to improve design flexibility and ensure a citation exists for the quote
## [lrndesign-contentblock](https://github.com/LRNWebComponents/lrndesign-contentblock)
- a simple content block that has a number of options for being presented

## lrndesign-materialwordart
- fork / based on https://github.com/johnnyboyct/material-word
- Provide a simple way of making cool wordart from letters / words
- *special note: we need to patch something downstream to be able to use this as it doesn't like 2-way data binding to word property :\*
## [lrndesign-card](https://github.com/LRNWebComponents/lrndesign-card)
- Fork of or based off of https://www.webcomponents.org/element/PolymerElements/paper-card and http://materializecss.com/cards.html
- Provide a way of representing an item for overview purposes / having a lot of information in a consistent space
## lrndesign-presentation
- Fork of or based off of https://github.com/ChristianKohler/web-presentation
- Provide a way of presenting a "power-point" style presentation of material to navigate through
## [lrndesign-contentsequencer](https://github.com/LRNWebComponents/lrndesign-contentsequencer)
- Wrapping of https://github.com/googlecodelabs/codelab-components
- Provide a "one page app" feel to a lesson that can function as a stand alone. https://www.youtube.com/watch?v=Dzv4ESis9AA for example describing this
## [lrndesign-contactcard](https://github.com/LRNWebComponents/lrndesign-contactcard)
- A stand alone contact card for presenting information about a person
- Probably useful for profiles and listings of users in a course

## [lrndesign-biocard](https://lrnwebcomponents.github.io/lrndesign-biocard/components/lrndesign-biocard/)
- A "meet your instructor" card for presenting static info about an instructor 
- Includes a button to schedule appointment with instructor, video conference link info, social info, etc. 
## [lrndesign-avatar](https://github.com/LRNWebComponents/lrndesign-avatar)
- fork of / based on https://www.webcomponents.org/element/Abe90/paper-avatar/demo/demo/index.html
- Provide a way of creating an icon for anything. It has support for jdenticon or doing it via letters or an image
## lrndesign-datatable
- fork of / based on https://github.com/Saulis/iron-data-table
- Provide a way of creating a table visualization to information that is sortable
- will have sub-elements of some form, probably iron atoms
## lrndesign-qr
- Fork of https://github.com/educastellano/qr-code
- Provide a way of easily generating a QR code for visualzing anything (most common use-case a link)
## lrndesign-progress
- Fork of https://www.webcomponents.org/element/vguillou/material-progress
- Provide a way of visualizing basic data about A vs B vs C
## lrndesign-chip
- fork of / based on https://www.webcomponents.org/element/WebPaperElements/paper-chip and/or http://bendavis78.github.io/paper-chip/paper-chip/index.html
- Provide a way of creating a small "chip", useful in overviews / "tag" style listings
## lrndesign-image
- Provide a simple wrapper on top of images for more advanced customizations
- Support for multiple output / format options such as..
  - **parallax**
    - fork of / based on https://www.webcomponents.org/element/vguillou/parallax-element/demo/demo/index.html
    - Provide a simple way of doing parallax images
- editor (photoshop thing) https://www.webcomponents.org/element/IngressoRapidoWebComponents/creative-photo-editor
## lrndesign-imagegallery
- Provide simple way of presenting a lot of images in a gallery of different formats
  - **random image presentation**
    - https://www.webcomponents.org/element/kilombo/random-image
  - **carousel**
    - https://www.webcomponents.org/element/annsonn/fancy-carousel?code=97356eb3339f5e4a4521
## [lrndesign-imagecarousel](https://lrnwebcomponents.github.io/lrndesign-imagecarousel/components/lrndesign-imagecarousel/)
- Provides carousel structure for image display 
- Navigate images side to side
## lrndesign-audio
- Ensure we have some control over what the browsers all want to default <audio> to mean
  - **simple**
    - fork of https://www.webcomponents.org/element/gorork/paper-audio-player & https://www.webcomponents.org/element/Link2Twenty/wave-player?code=3857636ac4044fd5743a
    - Simple wrapper on audio tag that's very clean and standardized
# lrnsys ontology
These are components that help glue the experience together. They generally aren't used by themselves as they are at the atomic level but are used in lrn and lrndesign components in order to create consistent behaviors and experiences downstream.
## [lrnsys-layout](https://github.com/LRNWebComponents/lrnsys-layout)
- Provide reusable layout widgets and elements for building systems
- Dialogs, drawers, collapselists, etc

## [lrnsys-behaviors](https://github.com/LRNWebComponents/lrnsys-behaviors)
- provides behaviors to be implemented by lrn and lrndesign components that desire object consistency across elements
- useful for building new lrn components that have a display connotation (for example)

## [lrnsys-button](https://github.com/LRNWebComponents/lrnsys-button)
- provide a consistent and accessible button with link, hover, icon and color capabilities
- Wrapper on top of standard paper-button + a tag functionality with support for iron-icon
- Useful for building interfaces and wiring up all "buttons" to present in a drop in accessible, well styled, and visually matching manner
## lrnsys-lti
- provide a tag that can do LTI launches for data, basically a glorified OAuth and iframe wrapper (woo)
## lrnsys-pdf
- Fork of https://www.webcomponents.org/element/IngressoRapidoWebComponents/pdf-browser-viewer
- Provide a way of visualizing a pdf in context
## lrnsys-lazyload
- Fork of the one that does that
- lazy load images as you get to them
## lrnsys-beacon
- a method of triggering an xAPI / caliper event
- activator (javascript callback to determine when to fire / event listener)
## [lrnsys-randomimage](https://github.com/LRNWebComponents/lrnsys-randomimage)
- add collection of images to a pool for random display
- use as base for a free writing, random prompt generation, etc. 
- eventually try to make it also include random text, random math, random sound, video clip, etc. 

## lrnsys-xapi
- an xapi statement generator
- callback location
```
<lrn-xapi callback="whatever.com/xapi">
{
	"verb": "viewed",
	"actor": {
		"mbox": "btopro@some.place",
		"name": "btopro"
	},
	"authority"...
	"object"...
}
</lrn-xapi>
```
## lrnsys-nodetree
- a fork of https://www.webcomponents.org/element/vpusher/paper-tree?code=9c7226331a20915bea54
- a hierarchy that can be collapsed and expanded by passing it a simple json array
## lrnsys-randomimage
- input a pool of images
- generates a random selection from the pool
## image-inspector
- input a src for image
- zoom in, zoom out, rotate right, rotate left, mirror, and show image in new window
# oer-schema
OER Schema is a related community project. One of the goals of LRN is to seemlessly integrate OERSchema in such a way that end-users are writing pedagogically relevant content that by the descisions of tag choice are also informing machines about the educational significance of the material.

This tag / series of tags will be fleshed out as it makes sense, currently it's a simple wrapper tag that ensures that the material has `<div prefix="oer: http://oerschema.org/">` appended to it.
