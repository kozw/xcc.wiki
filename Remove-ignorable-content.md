You can instruct XCC to explicitly remove all ignorable content from XAML. Ignorable content in XAML are elements and attributes in namespaces referenced in the ```mc:Ignorable``` attribute (where mc is the prefix for xml namespace ```http://schemas.openxmlformats.org/markup-compatibility/2006```).

Removing ignorable content is useful in cases where the actual XAML compiler is unable to handle elements and attributes defined in the markup-compatibility namespace. Some versions of the Xamarin XAML compiler seems to suffer from this issue.

### How to remove ignorable content
In order to remove all ignorable content you only need to add the following property to your .csproj:

```xml
<XccRemoveIgnorableContent>True</XccRemoveIgnorableContent>
```

Just right-click your project, select **Unload Project** followed by **Edit Project** and add the property. **Reload Project** when you're done. Remove the ```XccRemoveIgnorableContent``` property, or sets its value to False, to disable this behavior.

### What content is removed
The following elements and attributes are removed when remove ignorable content is enabled.
* The ```xmlns:mc``` declaration
* Both ```mc:Ignorable``` and ```mc:ProcessContent``` attributes defined on the root element
* All xmlns declarations referenced by ```mc:Ignorable```
* All elements and attributes in a namespace referenced by ```mc:Ignorable```

Example; the following XAML input
```xml
<UserControl
    x:Class="App2.MyUserControl"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:App2"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:win81="condition:WINDOWS_APP"
    xmlns:wp81="condition:WINDOWS_PHONE_APP"
    mc:Ignorable="d win81 wp81"
    mc:ProcessContent="win81:* wp81:*"
    d:DesignHeight="300"
    d:DesignWidth="400">
</UserControl>
```

will result in the following output when remove ignorable content is enabled.
```xml
<UserControl
    x:Class="App2.MyUserControl"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:App2">
</UserControl>
```

When ignorable content is **not** removed (which is the default XCC behavior), the following XAML will be written by XCC.
```xml
<UserControl
    x:Class="App2.MyUserControl"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:App2"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300"
    d:DesignWidth="400">
</UserControl>
```

### Requirements
Remove ignorable content is a feature introduced in XCC 1.0.7. If you are using an older version of XCC, you need to upgrade to 1.0.7 or higher.