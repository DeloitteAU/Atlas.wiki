The Sitecore ORM / Field mapper capability in Atlas allows you to map Sitecore items to POCOs (C# objects). 

# Enabling the Mapper
In order to use the Atlas mapper, you need to register both the ItemMapper and an ICache implementation from Atlas. You can use the WebCache implementation that Atlas ships with for this purpose or implement your own. Refer to the caching documentation for details. Register the following dependencies against the DI container used on your project:
- Interface `DeloitteDigital.Atlas.Mapping.IItemMapper, DeloitteDigital.Atlas` with implementation `DeloitteDigital.Atlas.Mapping.ItemMapper, DeloitteDigital.Atlas`
- Interface `DeloitteDigital.Atlas.Caching.ICache, DeloitteDigital.Atlas` with implementation  `DeloitteDigital.Atlas.Caching.WebCache, DeloitteDigital.Atlas` (or your own)


# Using the Mapper
The mapper can be used in 2 simple steps:

1. Annotating your view model with mapping attributes (see the various mapping attributes below)
2. Calling the `IItemMapper.Map<TViewModel>(Item item)` method which returns a newly created and populated/mapped view model object

## Create your view model 
Create a new C# class to act as your view model and add public properties for all values that you want to map to Sitecore. The full list of available attributes is below, but an example view model might look like this:

    public class Example 
    {
        [FieldMap]
        public string Title { get; set; }
       
        [ChildrenMap(ChildrenMapType.Direct)]
        public Example Children { get; set; }
    }

## Map an instance of this class 
Once registered, you can inject an `IItemMapper` into your controller renderings and start using it. If you are using the view rendering / rendering model capability in Atlas, then the item mapper is already available through the abstract `RenderingModel` base class. Refer to the view rendering documentation for details. 

If you use the IItemMapper directly, you can either let the mapper create the instance of the view model for you:

    var viewModel = ItemMapper.Map<Example>(item);

or you can pass in an already created object. The mapper will only act on the public properties with mapping annotations:

    var viewModel = new Example();
    return ItemMapper.Map(Example, item);

# Field Mapping Attributes
The field mapping allows you to map Sitecore fields to view model properties by simply adding a `[FieldMap]` attribute. By convention, the name of the view model property should match the name of the field in Sitecore - however, the actual Sitecore field to use can be overwritten using a parameter on the attribute. You can use code-generated field names here to ensure that you pick up changes to Sitecore field names. 

    [FieldMap]
    public string Title { get; set; }
    
    [FieldMap]
    public string MetaKeywords { get; set; }
    
    [FieldMap]
    public IFieldRenderingString KeyMessage { get; set; }
    
    [FieldMap("GeneralText")] // note - consider using the code generated field name here instead of a "magic string"
    public IFieldRenderingString Content { get; set; }

The field mapping attribute can be applied to a number of different property types:
- Bool (for e.g. checkbox field types in Sitecore)
- DateTime 
- Int / Double
- FieldRenderingString / MediaRenderingString / LinkFieldRenderingString (refer to the FieldRenderingString documentation) 
- String

## Multilist Field Mapping 

# Item Property Mapping Attribute

# Children Mapping Attribute

# Rendering Parameter Mapping Attribute

# Dictionary Mapping Attribute