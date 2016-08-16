**Note**: this features are for the next phase but it's absolutelly not restricted to do them whenever you want :cat:
## Feature 1: Important tracky marker
Each tracky could have the :star: switcher which will identify that "Wow! This was a gooood time spending.". So it's kinda the same as **favorite** or **important** flag. But in the future charts and reports it will be interpreted with utmost importance.

So the communication will be like `POST /toggleImportant?id=1` which will toggle the important state of particular tracky.

## Feature 2: Grouped by project trackies
This feature will affect the `GET /trackies` interface

Sometimes it's easier to understand what's going on if the trackies of the same type are grouped together. So lets take an example: consider we have the following trackies:

|           description           | project | start |  end  |
|:-------------------------------:|:-------:|:-----:|:-----:|
| just doing my job               | work    | 11:30 | 11:45 |
| another useless meeting in work :poop: | work    | 11:45 | 12:15 |
| fixing other's problems         | work    | 12:15 | 16:30 |
| doing some REAL work :+1:           | work    | 16:45 | 18:00 |

they all look the same and it would be nice if they are grouped into 1 tracky

|                      | project | start |  end  |
|:-------------------------------:|:-------:|:-----:|:-----:|
| +              | work    | 11:30 | 18:00 |

which will be collapsible / expandable

|                      | description | project | start |  end  |
|:-:|:--------------------:|:-------:|:-----:|:-----:|
| + |             | work    | 11:30 | 18:00 |
| | just doing my job               | work    | 11:30 | 11:45 |
| | another useless meeting in work :poop: | work    | 11:45 | 12:15 |
| | fixing other's problems         | work    | 12:15 | 16:30 |
| | doing some REAL work :+1:           | work    | 16:45 | 18:00 |

So, it should be done automatically on server based on some configuration triggers. 

The triggers could be like:
* `n` trackies of the same project are one after another
* `n` trackies of the same project are in `x` time frame
* `n` trackies with same description are one after another
* ...

the example json of grouped trackies could look like: 
```
[
    {
        "type": "group",
        "groupField": "project",
        "groupValue": "work",
        "start": "16.08.2016 11:30:00 GMT+0300", // can be null
        "end": "16.08.2016 18:00:00 GMT+0300", // can be null
        "children": [
            {
                "id": 1,
                "text": "just doing my job",
                "project": "work",
                "start": "16.08.2016 11:30:00 GMT+0300",
                "end": "16.08.2016 11:45:00 GMT+0300"
            },
            {
                "id": 2,
                "text": "another useless meeting in work",
                "project": "work",
                "start": "16.08.2016 11:30:00 GMT+0300",
                "end": "16.08.2016 11:45:00 GMT+0300"
            } // ...
        ]
    }, 
    {
        "type": "single",
        "id": 3,
        "text": "going home",
        "project": "other",
        "start": "16.08.2016 18:15:00 GMT+0300",
        "end": "16.08.2016 19:00:00 GMT+0300"
    }
]
```