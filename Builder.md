An API used for creating tracks.

## Properties
### .fillStyle
Colour of filled area

**Type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .font
Font of rendered text

**Type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .globalCompositeOperation
Global composite operation

**Type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .lineDash
Line dash

**Type: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)**

### .lineDashOffset
Line dash offset

**Type: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

### .lineWidth
Width of lines drawn

**Type: [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

### .strokeStyle
Font of rendered lines

**Type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .textAlign
Horizontal alignment of text

**Type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .textBaseline
Vertical alignment of text

**Type: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .physics
Returns all physics lines

**Returns: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .scenery
Returns all scenery lines

**Returns: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .powerups
Returns all powerups

**Returns: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .code
Deprecated. Use **[.toString()](#toString)**

**Returns: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

## Methods
### .arc(x, y, radius, startAngle, endAngle, [counterClockwise])
Add a circular arc to the current sub-path.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .arcTo(cpx, cpy, x, y, radius)
Add a circular arc to the current sub-path, using the given control points and radius. The arc is automatically connected to the path's latest point with a straight line, if necessary for the specified parameters.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .beginPath()
Resets the last known coordinates of the previous path.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .bezierCurveTo(p1x, p1y, p2x, p2y, p3x, p3y)
Add a cubic [Bézier curve](https://developer.mozilla.org/en-US/docs/Glossary/Bezier_curve) to the current sub-path.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .clear()
Clears the immediate canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .clearRect(x, y, width, height)
Clear an area on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .clip()
Not implemented

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**

### .closePath()
Close the gap in the current path.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .createImageData(width, height)
Create image data from a given width and height.

**Returns: [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**

### .drawImage(image, [sx], [xy], [sWidth], [sHeight], [dx], [dy], [dWidth], [dHeight])
Draw an image to the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .ellipse(x, y, width, height, rotation)
Draw an ellipse at a given point on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .fill(x, y, width, height)
Not implemented

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**

### .fillRect(x, y, width, height)
Fill an area on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .getImageData(x, y, width, height)
Not implemented

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**

### .getLineDash()
Get current line dash.

**Returns: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)**

### .lineTo(x, y)
Stroke to the specified coordinates.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .measureText(text)
Measures the width of the given text.

**Returns: [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**

### .moveTo(x, y)
Move to the specified coordinates on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .putImageData(data, [dx], [dy], [dirtyX], [dirtyY], [dirtyWidth], [dirtyHeight])
Put image data in the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .quadraticCurveTo(p1x, p1y, p2x, p2y)
Render a quadratic curve.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .rect(x, y, width, height)
Create a rectangular path from the specified data.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .restore()
Restore previous saved settings.

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**

### .rotate(radians)
Rotate the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .save()
Save the current settings.

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**

### .scale(x, y)
Scale the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .setLineDash(...arguments)
Sets the line dash.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .strokeLine(x, y, x2, y2)
Render a line on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .strokeRect(x, y, width, height)
Render a rectangle on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .strokeText(text, x, y)
Clear an area on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .toString()
Returns the working canvas as a string.

**Returns: [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .translate(x, y)
Translate the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .star(x, y)
Render a star powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .boost(x, y, angle)
Render a boost powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .gravity(x, y, angle)
Render a gravity powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .slowmo(x, y)
Render a slow-motion powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .bomb(x, y)
Render a bomb powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .checkpoint(x, y)
Render a checkpoint on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .antigravity(x, y)
Render a zero-gravity powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .teleport(x, y, x2, y2)
Render a teleporter powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .heli(x, y, time)
Render a helicopter vehicle powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .truck(x, y, time)
Render a truck vehicle powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .balloon(x, y, time)
Render a balloon vehicle powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**

### .blob(x, y, time)
Render a blob vehicle powerup on the canvas.

**Returns: [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**