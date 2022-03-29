Welcome to the toshi-nest wiki!

### SelectControl
The `<SelectControl/>` component allows users SINGLE SELECT from a list of options.

![Screenshot from 2022-03-29 11-52-29](https://user-images.githubusercontent.com/52944295/160500042-df3ecd44-8ec5-40a3-a5bd-345cc09cfb64.png)

```
import React, { useState } from "react";
import { SelectControl } from "@gns-science/toshi-nest";

const SelectControlExample = () => {
  const options = ["1", "2", "3"];

  const [selection, setSelection] = useState(options[0]);

  return (
    <SelectControl options={options} setOptions={setSelection} name={"select control demo}/>
  )
};
```
**props**
|Prop          |type        |
|--------------|-----------|
|options       |string[]    |
|setOptions    |(selection: string) => void |
|name          |string|


***

### ControlsBar
The `<ControlsBar/>` component takes a list of children, displays them with flex with wrapping, and adds `margin: 10px` to each children.

![Screenshot from 2022-03-30 09-49-22](https://user-images.githubusercontent.com/52944295/160704626-72f83c9e-02af-4758-baf4-dae0788e1aca.png)

```
import React from "react";
import { ControlsBar } from "@gns-science/toshi-next";

const ControlsBarDemo = () => {
  return (
   <ControlsBar>
     <Button1 />
     <Button2 />
   </ControlsBar>
  )
};
```
