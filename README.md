# NOWA-Challenge
## Extend Existing Codebase
 
Scenario: The [main.py](main.py) represents a simple bookmarking API. It consists of three endpoints, your taks is to extend it with a fourth endpoint which adds value to the API
 
Starter code:
 
```python
# main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, HttpUrl
from datetime import datetime
 
app = FastAPI()
 
bookmarks: dict[str, dict] = {}
 
class BookmarkCreate(BaseModel):
    url: HttpUrl
    title: str
    tags: list[str] = []
 
class Bookmark(BookmarkCreate):
    id: str
    created_at: datetime
 
@app.post("/bookmarks", response_model=Bookmark, status_code=201)
def create_bookmark(data: BookmarkCreate):
    import uuid
    bookmark_id = str(uuid.uuid4())[:8]
    bookmark = {
        "id": bookmark_id,
        "url": str(data.url),
        "title": data.title,
        "tags": data.tags,
        "created_at": datetime.now()
    }
    bookmarks[bookmark_id] = bookmark
    return bookmark
 
@app.get("/bookmarks", response_model=list[Bookmark])
def list_bookmarks():
    return list(bookmarks.values())
 
@app.get("/bookmarks/{bookmark_id}", response_model=Bookmark)
def get_bookmark(bookmark_id: str):
    if bookmark_id not in bookmarks:
        raise HTTPException(status_code=404, detail="Bookmark not found")
    return bookmarks[bookmark_id]
 
@app.delete("/bookmarks/{bookmark_id}", status_code=204)
def delete_bookmark(bookmark_id: str):
    if bookmark_id not in bookmarks:
        raise HTTPException(status_code=404, detail="Bookmark not found")
    del bookmarks[bookmark_id]
```
 
The task in detail:
 
Add a GET /bookmarks/search endpoint that allows filtering bookmarks by:
- tag (exact match, single tag)
- q (search term - matches if found in title)
- Both combined (AND logic)
 
Also: feel free to improve anything else you notice. Document your decisions in a few sentences.
