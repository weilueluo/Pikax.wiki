# **Pikax wiki**
> # this is unfinsihed and outdated

> # **Pikax.py**
## Pixiv Class
- init 
  - params: `__init__(self)`
- search 
  - params: `search(self, keyword, limit=None, type=None, dimension=None, mode=None, popularity=None)`
  - returns: `PixivResult` Object
- rank
  - params: `rank(self, mode='daily', limit=None, date=None, content=None)`
  - returns: `PixivResult` Object
- download 
  - params: `download(self, pixiv_result=None, pixiv_id=None, user_id=None, folder="")`
  - returns: `None`
- login 
  - params: `login(self, username, password)`
  - returns: `User` Object

## User Class
- init 
  - params `__init__(self, username, password)`
- favs 
  - params: `favs(self, type=None, limit=None)`
  - returns: `PixivResult` Object
- access
  - params: `access(self, pixiv_id, type=None)`
  - returns: `OtherUser` Object
### Todo:
