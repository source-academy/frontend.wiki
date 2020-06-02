2nd June 2020 Discussion - Tiffany & Jet

# Story XML Related Issues
### Backend should store these information for Story
1. Story filename (string, required)
2. Story title (string, optional)
3. open date (timestamp, required)
4. close date (timestamp, required)
5. isPublished (boolean, required)

### Ground Control should provide these functions
1. Upload/update Story XML to database
2. Update Story XML open/close date
3. Set publish/unpublish Story
4. Delete Story XML from database
5. Edit Story title (e.g. Into the Unknown)

### Game Dev should provide these functions
1. Download Story XML from database
2. Retrieve Story XML information from Ground Control

# Ground Control 

### Problem: Story XML does not have open/close dates tags
Previously, the Story XML release dates are synchronized with the Mission release date.
Hence the open/close dates are not included in the Story XML.

### Solution: Story Dropzone in Ground control
Create a Story Dropzone that allows users to enter open and close dates.

