# Project structure:

> The project is structured in a way that it was initialized by code initializer. Every file that has a *"strange"* name should be ignored by you. 

## File structure:
- temps_site
    - app
        - ignore the files inside
    - components
        - sections
            - some files
        - BandWebsite.jsx
        - config.jsx
    - public
        - config
            - configuration.json
        - group_images
            - some images in some folders
    - .gitignore
    - README.md
    - ignore this file
    - ignore this file
    - ignore this file
    - ignore this file
    - ignore this file
    - ignore this file

## Important descriptions

- `app` - this is the main folder of the project. It contains all the files that are used to run the project. 
- `components` - this folder holds the building blocks of the website.
    - `sections` - this folder holds the sections of the website. Each section is a separate file. 
    - `BandWebsite.jsx` - this file holds the main component of the website. It is the entry point of the project.
    - `config.jsx` - this file holds the configuration of the project. It is used to set up the project.
- `public` - this folder holds the public files of the project. **THIS IS THE FOLDER YOU SHOULD BE WORKING MOST WITH!**
    - `config` - this folder holds the configuration files of the project. 
        - `configuration.json` - this file holds the data about the band and a website. It is in json format as you can see, I will explain how to edit it further down the line.
    - `group_images` - this folder holds the images of the project.
- `.gitignore` - this file holds the files that should be ignored by git. You can add files that you do not want to be pushed to the repository.
- `README.md` - this file holds the information about the project. It is supposed to be technical information about the project. You can ignore it as well.

## Adding to site

> So the main part you have been waiting for...
> Adding to the site was made as simple as possible in the short ammount of time that I had.

### .json

> So what is json and how to edit it properly?

#### What is it?

> JSON is a human readable format for storing data in a structured way. We store it in these structures because it is easy to parse later in code and you don't need some fancy shmancy interperotrs and parsers to work with it.

#### Structure

> Typical structure looks like this:

```json
{
    "key": "value",
    "key2": {
        "key3": "value3"
    },
    "key4": [
        {
            "key5": ["value5.0", "value5.1"]
        },
        {
            "key6": "value6"
        }
    ]
}
```

> As you can see json consist of 3 main parts:

1. *Key* - this is the name that we assign to the value. Think of it as name of a bookshelf in a library.
2. *Value* - this is the value that we assign to the key. Think of it as the content of the bookshelf in a library.
3. *Structure* - this is the way we organize the data. There are 3 main types of structures:
    - *Object* - this is a structure that holds key-value tuples. It is represented by `{}` brackets.
    - *Array* (or *List*) - this is a structure that holds multiple values associated to one key, in *Object* we care abbout name, but in *Array* we care about ordinal possition. It is represented by `[]` brackets.
    - *String* - this is a structure that holds a single value. It is represented by `""` quotes.

> These structures can be nested inside each other. To create more complex structures.

> After the structure is written it will be accessed by the code in this manner:
```pseudocode
json_file.key4.key5[0] // this will get us to value5.0
```

> So if you want to add something to the site you need to add it to the json file. Remember different json file parts are separated by `,` comma. So if you want to add something to the json file you need to add it in the right place.

#### How to edit it?

> Editing can be done in any text editor, but I reccomend using the ones that I've talked about before.

### Adding extra part in the section without image

> I assume this will be the most common case for us.

1. Open the `configuration.json` file in the `public/config` folder.
2. Find the key value for the thing you want to add.
3. Add the new *Object* to the *Array* of the key value. **Remember that the objects in one array need to follow the same template!**
4. Save the file.

> Let's see this on the example of adding new show that we are going to play at.

1. Open the `configuration.json` file in the `public/config` folder.
2. Find the key value for the `shows`, it should look like this:
```json
{
    "shows": [
        {
            "id": 1,
            "venue": "Studentský majáles",
            "location": "Kampus Hybernská, Prague, CZ",
            "date": "2025-05-01",
            "time": "19:45",
            "ticketLink": null,
            "eventLink": "https://www.instagram.com/p/DI_jmGJI_4H/?img_index=1",
            "googleMapsUrl": "https://maps.app.goo.gl/4bxTuvEnTxXdVkt69"
        }
      ]
}
```
3. Add the new *Object* to the *Array* of the key value. **Remember that the objects in one array need to follow the same template!**
```json
{
"shows": [
        {
          "id": 1,
          "venue": "Studentský majáles",
          "location": "Kampus Hybernská, Prague, CZ",
          "date": "2025-05-01",
          "time": "19:45",
          "ticketLink": null,
          "eventLink": "https://www.instagram.com/p/DI_jmGJI_4H/?img_index=1",
          "googleMapsUrl": "https://maps.app.goo.gl/4bxTuvEnTxXdVkt69"
        },
        {
          "id": 2,
          "venue": "New show",
          "location": "New location",
          "date": "2025-05-02",
          "time": "20:00",
          "ticketLink": null,
          "eventLink": null,
          "googleMapsUrl": null
        }
      ]
}
```

4. Save the file.

> Note that `null` value means that there is no value for this key. So if you do not have a link to the event or google maps, you can just leave it as `null`.

### Adding extra part in the section with image

> This adds one little step to the process. Before you start adding the new part, you need to add the image to the `public/group_images` folder. After that you can follow the same steps as in the previous section. Note that pointing to an image is done by using the path as if you were in the `public` folder. So if you want to point to an image in the `public/group_images` folder, you need to use the path `/group_images/full_file_name.file_format`.

> Please try to keep the file names consistent with my format, so **no spaces, no special characters, no capital letters**. Only use `-` and `_` to separate words.

> That is all for now, if you have any questions don't hesitate to ask them in the private chat. I will try to answer them as soon as possible.

