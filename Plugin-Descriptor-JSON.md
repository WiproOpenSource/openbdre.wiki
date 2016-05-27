```javascript
{
  "plugin-details": {
    "name": "blah"
  },
  "plugin-dependency": {
    "blah": "blah"
  },
  "plugin-config": {
    "blah": "blah"
  },
  "install": {
    "fs": [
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