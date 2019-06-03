Most of the functions of the library return a `Search.SearchResult`, this is a structure that contains the following elements:
```Cs
// All doujinshi of the search, see below
GalleryElement[] elements;

// Number of pages available
int numPages;

// Number of doujinshi per page
int numPerPage;
```

GalleryElement is the representation of a doujinshi, it contains the following elements:
```Cs
// ID of the doujinshi
long id;

// ID of the media, used to get the pages
string mediaId;

// Title in English
string englishTitle;

// Title in Japanese
string japaneseTitle;

// English title "cleaned"
string prettyTitle;

// Doujinshi pages
Page[] pages;

// Cover page
Page cover;

// Thumbnail page
Page thumbnail;

// Number of pages
int numPages;

// Seams to always be an empty string ?
string scanlator;

// Date when the doujinshi was uploaded
DateTime uploadDate;

// Tags contained in the doujinshi
Tag[] tags;

// Number of people who put this doujinshi in their favorite
int numFavorites;

// URL of the doujinshi
Uri url;
```

Page is the representation of a doujinshi page, it contains the following elements:
```Cs
// Width of the page
int width;

// Height of the page
int height;

// Format of the page, either PageFormat.JPG or PageFormat.PNG
PageFormat format;

// Image of the page
Uri imageUrl;

// Preview of the page, null for cover and thumbnail
Uri previewUrl
```

Tag is the representation of a tag, it contains the following elements:
```Cs
// ID of the tag
int id;

// Type of the tag, must be one of the following: Tag, Character,
// Language, Parody, Category, Artist or Group
TagType type;

// Name of the tag
string name;

// Url of the tag in the format /tag/[name], the full URL is https://nhentai.net/tag/[name]/
string url;

// Number of doujinshi with this tag
int count;
```