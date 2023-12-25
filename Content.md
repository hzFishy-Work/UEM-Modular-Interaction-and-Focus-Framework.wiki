# Global view
**First of all**, when you add this framework to your project you can see the `ModularInteractionAndFocusFramework` folder in your `Content` Folder
Inside, there are 3 elements:
- A `ModularInteractionAndFocusFramework_Content` folder

   This is where you will setup and use everything.
- A `Other` folder

   This folder contains the [Starter Content](https://docs.unrealengine.com/5.0/en-US/starter-content-in-unreal-engine/), you don't **need** its content if you already have a game with gamemode, characters, [...] already setup.

   I suggest you to delete it if you don't want extra assets to store on your disk, but **beware**, some of the pre-configured examples use some of the Starter assets, please try replacing those to avoid broke references.
- A `ExampleMap` level

   The default map where you can test the features

---
# Per-folder/asset view
Inside the `ModularInteractionAndFocusFramework_Content` folder, you have many folders and 3 assets
<img width="727" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/f078fc36-022c-4d5b-9480-012b8846132a">


## `CharacterExamples`
<img width="176" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/419dadae-3e00-4468-a31f-68a35817d2d7">

  There are 2 pre-configured player Characters, a first person and a third person.

  *Note: To change the player character that is used when playing, go to the `World Settings` window, inside `Selected GameMode` you can change the `Default Pawn Class` to the one you want*

<img width="843" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/98387205-5641-4fe1-94b3-5a77a6ba609d">


## `DemoOnly`
<img width="176" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/07850458-a73b-457e-b7f7-867ada771c2a">

  It only contains a `Widget` that shows the example keys and a folder with the `Roboto` font (this font is used in the focus widget, with the custom structures)

  Everything located inside this folder can be ignored and deleted if you don't need it.

## `FocusActors`
  
<img width="169" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/828defb0-a1f2-4ae5-ae73-1cfbc490550c">

A child and a ParentBase actor for the actors that are `FocusOnly`

## `InteractionActors`
  <img width="165" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/ffbd0617-692b-44cf-ae1b-759f8b01b97b">

A ParentBase actor for the actors that are `interactable` and a `Use` folder containing a ParentBase actor for all the actors that you can `Use` as well as a child (a Door) as an example.

<img width="177" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/a500af4c-4b59-446f-af46-8196d4b7423e">


## `InteractionSceneComponents`
  
<img width="166" alt="image" src="https://github.com/hzFishy-Work/UEM-Modular-Interaction-and-Focus-Framework/assets/84443782/8324fef2-c819-4217-bd0e-f56771dbaf13">

## `Utility`
  x
## `ACBP_Interaction`
  x
## `SCBP_Focus_ParentBase`
  x
## `WBP_FocusOverlay`
  x
