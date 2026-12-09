# Studio tour

Studio is where you build. One window, a 3D view in the middle, and panels around it for everything else.

![Aero Studio with the Explorer, 3D viewport, and Properties panel](/_content/Aero.Shared/images/landing/interfaces/studio.png)

## The panels

The viewport takes up the center. This is your place, rendered live. Click parts to select them and drag to move them. Scripts open as tabs over the viewport.

The Explorer sits on the right. It lists everything in the place as a tree. Right click anything for options. Services are listed at the root. Hide one from its context menu or bring it back from View > Services. The search box above the tree filters the list on `class:Part`, `name:Door`, or `Transparency>0.5`.

Properties sits next to the Explorer. It shows the settings of whatever you selected. Change a number or a color and the viewport updates right away. Right click a value to copy it or reset it to the class default, and use the search box to find a row by name.

Output runs along the bottom. Script errors and printed messages show up here, oldest or newest first, with a timestamp on each line by default. The header filters by text and turns each severity on and off with a colored count, and the menu at its right end sets the row order, copies or exports what you see, clears the view, and shows or hides the command bar. Double click a line that mentions a script and Studio jumps straight to it. The command bar underneath runs Luau right away. Pick the Edit, Server, or Client target, type a line, and press Enter. Shift+Enter starts a new line, Up and Down walk previous submissions, and command.help lists the built-in commands. Font size, row cap, timestamps, word wrap, and repeat collapsing sit on the Output page under Edit > Settings.

The Insert palette hides on the left until you need it. Press Ctrl+I to open it, search for what you want, then drag it into the viewport or the Explorer.

## The ribbon

The fixed bar at the top is the ribbon. Its first row holds the File, Edit, Tools, View, and Test menus, Undo and Redo, the Home and View tabs, the playtest controls, your account, Help, and a chevron that collapses the bar to just that row. Drag the thin handle at its bottom edge to make it taller.

The Home tab holds the clipboard actions, the Select, Move, Scale, and Rotate tools, grid and rotation snapping with their step sizes, and an Add dropdown for inserting objects. When the window is narrow, trailing groups move into a More menu instead of scrolling.

Select, Move, Scale, and Rotate change how dragging behaves. Keys 1 through 4 switch between them fast.

Play starts a full test with everything running. Run starts a server only test with no player character. Pause freezes the test. Reset ends it and puts your place back exactly how it was. Step moves one frame at a time while paused.

Undo and Redo cover place edits, so you can experiment freely. Each one selects the parts it changed, so you can carry on with them right away.

## Saving and files

The File menu has New, Open, Save, Save As, and Place History. A new place stays called Untitled until you save it.

Studio keeps track of unsaved changes and asks before you throw them away. It also saves a backup copy in the background, so if Studio ever closes unexpectedly it will offer to recover your work. Recent places are listed under File if you want to jump back in.

Place History records a version of the open place whenever you open it, save it, autosave, or start a playtest. Open File > Place History to see your versions with the newest first, along with what changed between each one and the version before it.

You can search by checkpoint name or time, or use the All, Checkpoints, and Playtests filters to narrow things down. When you select a version, Studio counts what restoring it would add, remove, and change.

The place diff groups those changes together, like "3 PointLight under Workspace.Light". A comparison switch lets you check a version against the one before it or against your current place.

Place files use the .aepl extension, and you never need to open one outside Studio.

Sometimes opening a file shows a Place Repaired message. It lists what Studio dropped or moved to get the file to load, and gives you the choice of Save Now or Later. You can wait on saving, but servers won't run the place until it's saved with the fixes.

## Copying and inserting

Cut, Copy, Paste, Paste Into, Duplicate, and Delete work the way you'd expect. Paste and Duplicate put copies next to the originals, while Paste Into drops the clipboard inside the selected object instead. Press F to frame the selected part in the viewport.

To add something new, use the Add dropdown on the Home tab, or open the Insert palette and pick what you need. Parts and models go into the world, scripts open in the editor right away, and interface objects land where they belong on screen.

## View and settings

View switches the viewport between Lit, Unlit, and Wireframe, and toggles a small diagnostics readout.

Edit holds Settings and Keyboard Shortcuts. Both apply the moment you change them. There is no restart step.

Under Help you will find About. It names your exact build and source commit. Quote those in a bug report. Studio comes in a dark and a light theme, and you can rearrange the panels under View.

## See also

Work through [Your first place](../tutorials/first-place.md) to build and script something small, then read [Testing your place](../tutorials/testing-your-place.md). Browse the [API Reference](../api/index.md) when you start adding behavior to your place.
