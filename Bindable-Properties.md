##### Anatomy of a Bindable Property

`public string Text`
`{`
  `get { return _text; } // Getter returns backing field`
  `set`
  `{`
    `if (value != _text) // Only update field if value is changed`
    `{`
      `_text = value;    // Set backing field`
      `NotifyPropertyChanged(nameof(Text)); // Alert subscribers to change in Property with name of property`
    `}`
  `}`
`}`

`[SerializeField]`
`string _text;`

##### Visual Studio Code Snippet
Included in Unity-MVVM is a Visual Studio [code snippet](./Assets/Unity-MVVM/VS/bindprop.snippet) which is helpful for writing bindable properties in your ViewModel. To install on Windows, open the .snippet file with Visual Studio.

Once this is installed type bindprop + (Tabx2) to create a bindable property snippet