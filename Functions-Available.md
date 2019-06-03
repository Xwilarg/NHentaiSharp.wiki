You can use the following functions to interact with the library, for more information about what they return, see the [Search Result](Search-Result) page.
```Cs
// Search for doujinshis given some tags
public static async Task<Search.SearchResult> SearchByTagsAsync(params string[] tags);

// Same as above, optionally can provide the page
public static async Task<Search.SearchResult> SearchByTagsAsync(string[] tags, int page);

// Search for doujinshi given the ID of a tag
public static async Task<Search.SearchResult> SearchByTagIdAsync(int id, int page = 1);

// Search for a doujinshi given it ID
public static async Task<Search.GalleryElement> SearchByIdAsync(int id);

// Search for doujinshis, optionally can provide the page
public static async Task<Search.SearchResult> SearchAsync(int page = 1);
```

By default a tag is just a string containing it value, but you can use the following functions to improve your search:
```Cs
// Get the exact match
public static string GetExactTag(string tag);

// Get a category tag, Search.TagType must be one of the following: Tag, Character,
// Language, Parody, Category, Artist or Group
public static string GetCategoryTag(string tag, Search.TagType type);

// Get a tag to exclude from the search
public static string GetExcludeTag(string tag);
```

All functions are static so you don't need to create an instance of the class to use it:
```Cs
var res = await NHentaiSharp.Core.SearchClient.SearchByIdAsync(161194);
```