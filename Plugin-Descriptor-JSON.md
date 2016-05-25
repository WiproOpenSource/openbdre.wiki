```javascript
{
  "plugin-details":
  {
    name: "blah"
  },
  "plugin-dependency":
  {
    blah: "blah"
  },
  "plugin-config":
  {
    blah: "blah"
  },
  "install": {
    fs:
      [
        {
        action:"FILECOPY",
        src: "somefile/in/the/plugin/archive",
        dest: "ud-ui/jsps/views/xx",
        chmod: "777",
        replace: true
        },
        {
        action:"FILECOPY",
        src: "somefile/in/the/plugin/archive2",
        dest: "ud-ui/jsps/views/xx2",
        chmod: "666",
        replace: false
        },
        {
        action:"FILECOPY",
        src: "somefile/in/the/plugin/archive3",
        dest: "ud-ui/jsps/views/xx3",
        chmod: "666",
        replace: false
        }
      ],
      metadata:
      [
        {
          action:"INSERT",
          tableName: "PROCESS_TYPE",
          data: [
            "1,'rec1',0",
            "2,'rec2',0"
            ]
        },
        {
          action:"INSERTORUPDATE",
          tableName: "WORKFLOW_TYPE",
          data: [
            "1,'rec1',0",
            "2,'rec2',0"
            ]
        }
        ]
    
  },
  "uninstall": {}
}
```