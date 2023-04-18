# Reading

Lute comes with a tutorial demo, so you can try it out yourself ... but here's a very brief overview of the key features:

When you first open a text, it will look something like this:

> ![image](https://user-images.githubusercontent.com/1637133/229636558-27c92714-1f48-4ca2-867b-c1a0e20a391e.png)

All of these words are blue because they are "unknown" - according to Lute, this is the first time you're seeing these words.

If you click on a word, you can add a definition and some detail:

> ![image](https://user-images.githubusercontent.com/1637133/229637098-f8b2a7a6-a1da-4e59-9403-73ca627e96f3.png)

When you save the term, the reading pane is updated:

> ![image](https://user-images.githubusercontent.com/1637133/229637252-ee2db1c6-3201-4213-8551-4353cf62543e.png)

If you hover over the word, the information is shown in a pop-up:

> ![image](https://user-images.githubusercontent.com/1637133/229638180-6380b46d-a3d1-44c6-b4bd-c1bbc4d43558.png)

When you are done reading a page, you can mark any remaining terms as "well known" using the checkmark buttons at the bottom of the page:

> ![image](https://user-images.githubusercontent.com/1637133/229638459-87024c96-3f7c-4d6f-946f-28bbb724ed1f.png)

The green checkmark sets any blue items to "well known", the checkmark with the ">" sets all to well-known and moves to the next page.

Here's what the page looks like after the green checkmark is clicked:

> ![image](https://user-images.githubusercontent.com/1637133/229638664-a18468fc-2714-4b72-99d3-90e6a405e1ed.png)

Lute has other features like hotkeys to quickly set term statuses (New, Learning, Well-known, Ignore), bulk updates, parent terms, term images, etc.  You can try these out in the tutorial (text below).


## Tutorial

Lute comes with a "Tutorial" text so you can try things out.  Below is the text of that Tutorial.

---

Welcome to Lute!  This short guide should get you going.

Navigation

This tutorial has multiple pages.  Above the title are some arrows to navigate forwards and backwards.  In longer texts, you can jump forward or back ten pages at a time as well.

1. The Basics

All of these words are blue because they are "unknown" - according to Lute, this is the first time you're seeing these words.

You can click on a word, and create a definition.  For example, click on this word: elephant.

When the form pops up in the right-hand frame, a dictionary is loaded below.  Copy-paste something from the dictionary into the translation, or make up your own, mark the status, add some tags if you want (eg, type "noun" in the tags field), and click save.  From now on, every English text that you read that contains the word "elephant" will show the status.  If you hover over any "elephant", you'll see some information.

1.1 Multiple dictionaries.

Next to the term is a small arrow, "Lookup".  If you click on this repeatedly, Lute cycles through the dictionaries that you configure for the language in the "Languages" link on the homepage.

1.2 Images

For this demo, English has been configured to do an image search for the second English dictinary, so if you click on the arrow, you'll see some happy elephants (if you clicked on elephant!).

You can also click on the little "eye icon" next to the term, and it opens up a common image search URL.

In either case, if you click on one of the images shown in the list, that image is saved in your public/media/images folder.  When you hover over the word in the reading pane, that picture is included in the word hover.  Try adding an image for your elephant by clicking on the term, clicking the eye icon, and clicking a picture you like.  Then hover over your elephant.

Note: sometimes these images make _no sense_ -- it's using Bing image search, and it does the best it can with the limited context it has.

2. Multi-word Terms

You can create multi-word terms by clicking and dragging across multiple words, then release the mouse.  Try creating a term for the phrase "the cat's pyjamas", and add a translation and set the status.

(A brief side note: Lute keeps track of where you are in any text.  If you click the Home link above to leave this tutorial, and later click the Tutorial link from the Text listing, Lute will open the last page you were at.)

3. Parent Terms

Sometimes it helps to associate terms with a "parent".  For example, the verb "to have" is conjugated in various forms as "I have a cold", "he has a dog", "they had dinner".  First create a Term for "have".  Then create a Term for "has", and in the Parent field start typing "have".  Lute will show the existing Term "have" in the drop down, and if you select it, "has" will be associated with that on save, and when you hover over "has" you'll see the parent's information as well.

If you enter a non-existent Parent word, Lute will create a placeholder Term for that Parent, copying some content from your term.  For example, try creating a Term for the word "dogs", associating it with the non-existent Term "dog".  When you save "dogs", both will be updated.

4. Mark the remainder as "Well Known"

When you're done creating Terms on a page, you will likely still have a bunch of blue words, or "unknowns", left over, even though you really know these words.  You can set all of these to "Well Known" in one shot with the green checkmark at the bottom of the page ("Mark rest as known").  Try that now to see what happens.  This button only affects words on the current page, so when you go to the next page, you'll see that some words are still unknown.

There are other buttons at the bottom of the page.  The green checkmark with the arrow sets the remaining unknowns on the current page, and also goes to the next page.

5. Keyboard shortcuts

The small blue question mark in the header shows some keyboard shortcuts.  If you click on a word, it's underlined in red: that's the active term.  You can then hit the Left or Right arrow to move around.  You can also set the status of the word by hitting 1, 2, 3, 4, 5, I, or W.

6. Bulk updates

If you hold down Shift and click a bunch of words, you can bulk update their statuses.

All done this text!

Lute keeps track of all of this in your database.  There's a tutorial follow-up: go to the Home screen, click the Texts link, and choose the "Tutorial follow-up".

