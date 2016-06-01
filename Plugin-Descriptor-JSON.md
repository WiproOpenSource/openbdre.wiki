Following is the high level json schema. Generate equivalent Java bean using http://www.jsonschema2pojo.org/


```javascript
{
  "plugin-details": {
    "plugin-id": "td-support",
    "name": "Teradata Support",
    "description": "This plugin adds Teradata Support",
    "version": 1,
    "author": "John Doe",
    "plugin-website": "http://bdreplugin.com",
    "uninstallable": true
  },
  "plugin-dependency": [
    {
      "plugin-id": "minimal",
      "version": 10,
      "version-level": ">="
    },
    {
      "plugin-id": "semantic-support",
      "version": 10,
      "version-level": "="
    }
  ],
  "install": {
    "fs": [
      [
        "action":"FILECOPY",
        "sourceLocation":"somefile/in/the/plugin/archive",
        "destinationLocation":"ud-ui/jsps/views/xx",
        "permission":"777",
        "copy":true
      ],
      [
        "FILECOPY",
        "somefile/in/the/plugin/archive",
        "ud-ui/jsps/views/xx",
        "777",
        true
      ],
      [
        "FILECOPY",
        "somefile/in/the/plugin/archive",
        "ud-ui/jsps/views/xx",
        "777",
        true
      ]
    ],
    "metadata": {
      "insert": [
        {
          "tableName": "PROCESS_TYPE",
          "data": [
            "1,'rec1',0",
            "2,'rec2',0"
          ]
        },
        {
          "tableName": "PROCESS_TYPE",
          "data": [
            "1,'rec1',0",
            "2,'rec2',0"
          ]
        },
        {
          "tableName": "WORKFLOW_TYPE",
          "data": [
            "1,'rec1',0",
            "2,'rec2',0"
          ]
        }
      ]
    }
  },
  "uninstall": {}
}
```