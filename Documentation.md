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
    <SelectControl selection={selection} options={options} setSelection={setSelection} name={"select control demo}/>
  )
};
```
**props**
|Prop          |type        |
|--------------|-----------|
|selection     |string   |
|options       |string[]    |
|setSelection    |(selection: string) => void |
|name          |string|


***

### ControlsBar
The `<ControlsBar/>` component takes a list of children, displays them with flex with wrapping, and adds `margin: 10px` to each children.

![Screenshot from 2022-03-30 09-49-22](https://user-images.githubusercontent.com/52944295/160704626-72f83c9e-02af-4758-baf4-dae0788e1aca.png)

```
import React from "react";
import { ControlsBar } from "@gns-science/toshi-nest";

const ControlsBarDemo = () => {
  return (
   <ControlsBar>
     <Button1 />
     <Button2 />
   </ControlsBar>
  )
};
```

### MultiSelect
The `<MultiSelect/>` component allows multiple selections from a list of options.

![Screen Shot 2022-03-31 at 10 54 43 AM](https://user-images.githubusercontent.com/78287649/160937855-e908348d-a715-4238-b3d7-6cd0c63db948.png)

```import React, { useState } from "react";
import { MultiSelect } from "@gns-science/toshi-nest";

const MultiSelectExample = () => {
  const options = ["1", "2", "3"];

  const [selection, setSelection] = useState(options[0]);

  return (
    <MultiSelect 
      selected={selection} 
      options={options} 
      setOptions={setSelection} 
      name={"MultiSelect"}
    />
  )
};
```
**props** 
| Prop        |Type         |
| ----------- | ----------- |
| options     | string[];   |
| selected    | string[];   |
| setOptions  | (selections: string[]) => void |
| name | string |

