# Yokai

Yokai is a pixel art editor.

This documentation is aimed at users of the software, it is not coding documentation for developers. 

## Basic Usage

When starting Yokai you will be presented with the options **New Image** and **Open Image**, these show whenever you don't have any tabs open. Click either one of these buttons to get started.

Once you have a canvas open you can start drawing by left clicking or right clicking on the canvas. Like many images editors Yokai lets you choose two colours, one for left click and one for right click.

By default the **Pencil** tool is selected, colour 1 is set to black and colour 2 is set to white. You can change the tool you're using by clicking the buttons on the left and change the colours by clicking the coloured squares in the bottom left.

In the bottom right of the program you will see the currently selected tool, the zoom level, the canvas size and the position of the cursor.

You can adjust the zoom level with the scroll wheel and click and drag with the middle mouse button to pan the canvas.

After you've completed your beautiful artwork click **File** > **Save** or press **Ctrl + S** to save it as a PNG image.

You will be warned when trying to close the program while there are any unsaved changes.

## Tools

You can change tools by clicking the buttons on the left or by pressing the keyboard shortcut for a tool. The keyboard shortcuts for tools are designed to be easily accessible with one hand instead of following convention.

### Pencil

Shortcut: **D** (for **D**raw)

The pencil tool lets you draw by clicking and dragging with the mouse.

Use left click and right click to draw with colour 1 and colour 2 respectively.

### Line

Shortcut: **A** (for **A** line)

The line tool lets you draw straight lines by clicking and releasing the mouse. While holding the mouse button you can press **Esc** to cancel drawing the line.

Use left click and right click to draw with colour 1 and colour 2 respectively.

### Rectangle

Shortcut: **R**

The rectangle tool lets you draw rectangles by clicking and releasing the mouse. While holding the mouse button you can press **Esc** to cancel drawing the rectangle. Currently you can only draw outlines not filled rectangles.

Use left click and right click to draw with colour 1 and colour 2 respectively.

### Circle

Shortcut: **C**

The circle tool lets you draw a circle or ellipse by clicking and releasing the mouse. While holding the mouse button you can press **Esc** to cancel drawing the ellipse. Currently you can only draw outlines not filled ellipsis.

Use left click and right click to draw with colour 1 and colour 2 respectively.

### Fill

Shortcut: **F**

The fill tool lets you flood fill the canvas areas of the canvas. Flood filling only spreads to adjacent pixels not diagonal pixels.

Hold **Ctrl** whilst using the fill tool to globally replace a colour instead of flood filling it. 

Use left click and right click to fill with colour 1 and colour 2 respectively.

### Rubber

Shortcut: **Q**

The rubber tool lets you erase parts of the canvas by drawing over them. Its essentially the same as using the pencil tool with the colour set to transparent.

Left click and right click do the same thing for this tool.

_Americans may be more familiar with calling this tool an eraser._

### Eyedropper

Shortcut: **E**

The eyedropper tool lets you select a colour on the canvas.

Use the left click and right click to set colour 1 and colour 2 respectively.

### Select

Shortcut: **S**

The selection tool allows you to select rectangular regions of the canvas. Once selected you can move, copy, delete or transform the selection.

You can move a selection by clicking and dragging with the mouse or by using the arrows keys.

Once you have finished with your selection you can press **Enter** to confirm the changes done to the selection. Using another tool, like drawing with the pencil tool, also does this automatically.

You can copy, cut or delete a selection by pressing **Ctrl + C**, **Ctrl + X**, or **Delete** respectively. After copying a selection you can use **Ctrl + V** to paste another copy of it onto the canvas. Currently copied selection are only for the program not the system clipboard.

Undoing while a selection is active will deselect it before making any other undos.

Pressing **Esc** or **Ctrl + D** will deselect the current selection if there is one.

## Palettes

Palettes can be selected within the palette popup, click the **Palette** button to bring up this popup. In the popup you will see the file path of the palette folder and a list any available palettes in there. Currently palettes must be manually added to the palette folder to be used.

Palette files use the Paint.net TXT format: A plain text file with colours all on separate lines in the hex format RGBA without a hashtag e.g. FF0000FF would be red. You can name the palette my adding a line like: `;Palette Name: My Palette` otherwise filename will be used. The extension of the palette file does not matter.

## Top Menu

The top menu allows you to run various commands in the program, (almost) all commands have keyboard shortcuts for them.

### File

**New (Ctrl + N)** opens a new canvas in a new tab with a given width and height.

**Open (Ctrl + O)** opens a given image in a new tab.

**Save (Ctrl + S)** saves the current canvas to a PNG file. If the canvas has not been saved before you will prompted with a file dialogue to choose a filename.

**Save As (Ctrl + Shift + S)** shows a file dialogue to save the canvas as a given PNG file.

### Edit

**Undo (Ctrl + Z)** undoes the last action.

**Redo (Ctrl + Y)** redoes the last action that was undone.

**Select All (Ctrl + A)** selects the entire canvas.

**Deselect (Ctrl + D)** deselects the current selection if there is one.

**Delete (Delete)** deletes the current selection from the canvas.

**Cut (Ctrl + X)** copies the current selection to the program clipboard then deletes it from the canvas.
 
**Copy (Ctrl + C)** copies the current selection to the program clipboard.

**Paste (Ctrl + V)** pastes the current contents of the program clipboard to the canvas. The pasted content is a selection and can be moved before applying to the canvas.

**Import (Ctrl + I)** import an image from a PNG file and add it to the current canvas. The imported image is a selection and can be moved before applying to the canvas.

### Canvas

**Resize Canvas (Ctrl + Shift + C)** brings up a popup allowing you to resize the current canvas. You can also choose the placement of the current content in this popup.

### Transform

**Flip Horizontally (Ctrl + F)** flips the current canvas or selection horizontally.

**Flip Vertically (Ctrl + Shift + F)** flips the current canvas or selection vertically.

**Rotate 90° Clockwise (Ctrl + R)** rotates the current canvas or selection 90° clockwise.

**Rotate 90° Anticlockwise (Ctrl + Shift + R)** rotates the current canvas or selection 90° anticlockwise.

### View

**Toggle Grid** shows or hides a grid on canvas.

**Edit Grid Size** brings up a popup allowing you to customise the size of the grid.

**Zoom In (Ctrl + =)** zooms in on the current canvas.

**Zoom Out (Ctrl + -)** zooms out on the current canvas.

**Zoom Reset (Ctrl + 0)** resets the zoom and panning on the current canvas.

### Testing

This menu option and all the commands in it are only available in debug mode.

**Test** runs all the automated tests.

### Command line usage

When running Yokai from the command line any PNG files included as command line arguments will be opened.
