Most of the functions of the library return a `Search.SearchResult`, this is a structure that contains the following elements:
```Cs
// All doujinshi of the search, see below
GalleryElement[] elements;

// Number of pages available
int numPages;

// Number of doujinshi per page
int numPerPage;
```

GalleryElement description:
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

// Date when the dounjinshi was uploaded
DateTime uploadDate;

// Tags contained in the doujinshi
Tag[] tags;

// Number of people who put this dounjinshi in their favorite
int numFavorites;
```