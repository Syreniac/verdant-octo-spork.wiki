Note: This is all talking about Work-in-progress stuff, so there will be some changes as I continue to work on it.

The current design of the UI has a few interesting pieces of programming in, and I thought I'd write a more extensive guide to it here rather than commenting the code, simply because one of my aims has been to make it so people can use it to make things without having to 100% understand exactly what is going on.

### UI_Elements

The basic component of the UI is a struct called UI_Element. On its own, it doesn't contain too much - a SDL_Rect representing an area on the screen, a pointer to a dynamically allocated array of UI_Actions and its inheritance data.

The inheritance data consists of 3 pointers to other UI_Elements; the parent one which is one is descended from, its first sibling (as in, another UI_Element that shares the same parent element) and its first child UI_Element.

This ends up giving us a tree/linked list hybrid data structure:

    parent
      ˄
      |
    UI_Element -˃ sibling
      |
      ˅
    child

Where you can treat each collection of children as a linked list as well as having a tree going down from parents to children.

This is important because it means that we can always be sure that the UI will render things in a specific order, as well as being able to cascade certain changes down to children recursively (such as moving). This is very helpful!

Each UI_Element contains several UI_Actions - things that that particular UI_Element might do. For example, being rendered on the screen is an UI_Action, as is responding to mouse clicks. These are stored in dynamic array inside the UI_Element, which helps keep it all in one place for us to deal with.

### UI_Actions

The two most important parts of a UI_Action are the response and the function. Response determines at what point in the game loop does that action need to be called, and is detailed as an enum in UIStructs.h (For example, the RENDER response means that the UI_Action needs to be performed whilst in the render part of the program)

The function of a UI_Action is the function that gets called when the appropriate part of the UI update cycle is here. They are all functions with the same arguments, such as this one:

    int UIAction_ClickAnywhere(UI_Action *action, va_list copy_from);

because it is using a va_list from stdarg.h, we can actually pass almost any argument we want into this, but these functions should not be called directly.

Instead, there is a function:

    void UIElement_Execute(UI_Element *element, enum Response response, ...);

which when given the pointer to a UI_Element and a given response code, will execute all the relevant UI_Actions. This will need specific arguments at different stages (e.g. GraphicsData during rendering).

UI_Actions are more complex structures than UI_Elements, contain several dynamic memory arrays. The 4 arrays are:

1. Companions - other actions that this one needs access to for writing or reading data from.
2. Integers - integers that the action needs.
3. Triggers - an array of UI_Triggers allowing the UI_Action to toggle the status of other actions (e.g. a button enabling another action)
4. Strings - various strings that the action needs.

Each of these dynamically allocated arrays also has an integers associated with them to help us loop through them, named num_of_[thing].

UI_Actions also have a few other pieces in them to help them do what they need to do. They have a status, which has varying effects depending on the specific function (most of the time, 0 means off, 1 means on).

They have a pointer to the UI_Element they are attached to, and may have a pointer to an external UI_Element other than the parent, which MUST be a sibling of the parent (so that we can catch and NULL the pointer if the other UI_Element is freed).

Because UI_Actions are very sensitive pieces of data, liable to crash the program completely and make functions way too long if you set the fields by hand, I've written a bunch of helper functions to set them up properly. These are all in the modularUIBackend.h file, named something like UIConfigure_[Thing], and will make an action of the appropriate type without any fuss.

### UI_Triggers

 UI_Triggers are simple collections of a UI_Action pointer, a status to move from and a status to move to. For example, if you want to toggle something from 0 (off) to 1 (on), you would have a trigger which goes from 0 to 1.
UI_Triggers are called by certain UI_Actions when they are activated (mostly just mouse clicking at the moment).

Like UI_Actions, rather than messing around making them manually, there's a handy helper function:

    UITrigger_Bind(UI_Action *action, UI_Action *target, int status_from, int status_to);

that automatically will attach a trigger to an action and set it up to switch the status of the target from status_from to status_to.

UI_Triggers are called sequentially, so it is entirely possible to write status changes that get instantly overwritten.

An example of UI_Actions and UI_Triggers being used together would be something like this (to make an element draggable when clicked):

    UIConfigure_FillRect(element,&element->actions[0],R,G,B); // Fill the UI_Element's rectangle every render frame
    UIConfigure_LeftClickRect(element,&element->actions[1]) // Do some triggers when clicked inside the rect
    UITrigger_Bind(&element->actions[1],  // Bind it to the LeftClickRect action
                   &element->actions[2], // Set it to target the action at address 2
                   0,                   // If the target action is off,
                   1);                 // turn it on
    UIConfigure_DraggableRectOverride(element,*element->actions[2]); // Create an action for dragging it around
    UIConfigure_LeftReleaseAnywhere(element, &element->actions[3]); // Do some triggers when left mouse is released anywhere
    UITrigger_Bind(&element->actions[3] // Bind to 3
                   &element->actions[2] // Target 2
                   1,                   // When the target is on
                   0);                  // Turn it off