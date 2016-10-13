#Stylish Database Diagram
![Stylish Database Diagram](https://i.imgur.com/GFSXlQ6.png)

In this diagram we can see how Stylish structures it self. It's very simple so not much work has to be done.

## Table Schemas
### `style_meta` table
```SQL
CREATE TABLE style_meta (
    id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    style_id INTEGER NOT NULL,
    name TEXT NOT NULL,
    value TEXT NOT NULL
);    

CREATE INDEX style_meta_style_id ON style_meta (
    style_id
);
```
### `styles` table
```SQL
CREATE TABLE styles (
    id INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    url TEXT,
    updateUrl TEXT,
    md5Url TEXT,
    name TEXT NOT NULL,
    code TEXT NOT NULL,
    enabled INTEGER NOT NULL,
    originalCode TEXT NULL,
    idUrl TEXT NULL,
    applyBackgroundUpdates INTEGER NOT NULL DEFAULT 1,
    originalMd5 TEXT NULL
);
```
