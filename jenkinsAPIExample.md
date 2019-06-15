Welcome to the jenkinsAPIExample wiki!
* get queue id  after build the job 

http://bkci.qa.web.com/jenkins/queue/item/16675/

* query job status 
http://bkci.qa.webex.com/jenkins/queue/item/16675/api/json?pretty=true
``` json 
{
  "_class" : "hudson.model.Queue$BuildableItem",
  "actions" : [
    {
      "_class" : "hudson.model.ParametersAction",
      "parameters" : [
        {
          "_class" : "hudson.model.StringParameterValue",
          "name" : "JavaParams",
          "value" : "3.6.0 0000 tsq4givr givr"
        }
      ]
    },
    {
      "_class" : "hudson.model.CauseAction",
      "causes" : [
        {
          "_class" : "hudson.model.Cause$UserIdCause",
          "shortDescription" : "由用户 admin 启动",
          "userId" : "admin",
          "userName" : "admin"
        },
        {
          "_class" : "hudson.model.Cause$UserIdCause",
          "shortDescription" : "由用户 admin 启动",
          "userId" : "admin",
          "userName" : "admin"
        }
      ]
    },
    {
      
    }
  ],
  "blocked" : false,
  "buildable" : true,
  "id" : 16675,
  "inQueueSince" : 1560567921503,
  "params" : "\nJavaParams=3.6.0 0000 tsq4givr givr",
  "stuck" : true,
  "task" : {
    "_class" : "hudson.model.FreeStyleProject",
    "name" : "Deploy_Package_DMZ",
    "url" : "http://bkci.qa.webex.com/jenkins/job/Deploy_Package_DMZ/",
    "color" : "blue"
  },
  "url" : "queue/item/16675/",
  "why" : "没有带有标签 ‘DMZ_TA_1_173.36.202.711’ 的节点",
  "buildableStartMilliseconds" : 1560567928259,
  "pending" : false
}

```
** "stuck" : true,**


* when it runing 

``` json 
{
  "_class" : "hudson.model.Queue$LeftItem",
  "actions" : [
    {
      "_class" : "hudson.model.ParametersAction",
      "parameters" : [
        {
          "_class" : "hudson.model.StringParameterValue",
          "name" : "JavaParams",
          "value" : "3.6.0 0000 tsq4givr givr"
        }
      ]
    },
    {
      "_class" : "hudson.model.CauseAction",
      "causes" : [
        {
          "_class" : "hudson.model.Cause$UserIdCause",
          "shortDescription" : "由用户 admin 启动",
          "userId" : "admin",
          "userName" : "admin"
        },
        {
          "_class" : "hudson.model.Cause$UserIdCause",
          "shortDescription" : "由用户 admin 启动",
          "userId" : "admin",
          "userName" : "admin"
        }
      ]
    },
    {
      
    }
  ],
  "blocked" : false,
  "buildable" : false,
  "id" : 16675,
  "inQueueSince" : 1560567921503,
  "params" : "\nJavaParams=3.6.0 0000 tsq4givr givr",
  "stuck" : false,
  "task" : {
    "_class" : "hudson.model.FreeStyleProject",
    "name" : "Deploy_Package_DMZ",
    "url" : "http://bkci.qa.webex.com/jenkins/job/Deploy_Package_DMZ/",
    "color" : "blue_anime"
  },
  "url" : "queue/item/16675/",
  "why" : null,
  "cancelled" : false,
  "executable" : {
    "_class" : "hudson.model.FreeStyleBuild",
    "number" : 15,
    "url" : "http://bkci.qa.webex.com/jenkins/job/Deploy_Package_DMZ/15/"
  }
}
``` 

```  json
  "executable" : {
    "_class" : "hudson.model.FreeStyleBuild",
    "number" : 15,
    "url" : "http://bkci.qa.webex.com/jenkins/job/Deploy_Package_DMZ/15/"
  }
```  
query job status 
http://bkci.qa.webex.com/jenkins/job/Deploy_Package_DMZ/15/api/json?pretty=true

```  json
{
  "_class" : "hudson.model.FreeStyleBuild",
  "actions" : [
    {
      "_class" : "hudson.model.ParametersAction",
      "parameters" : [
        {
          "_class" : "hudson.model.StringParameterValue",
          "name" : "JavaParams",
          "value" : "3.6.0 0000 tsq4givr givr"
        }
      ]
    },
    {
      "_class" : "hudson.model.CauseAction",
      "causes" : [
        {
          "_class" : "hudson.model.Cause$UserIdCause",
          "shortDescription" : "由用户 admin 启动",
          "userId" : "admin",
          "userName" : "admin"
        },
        {
          "_class" : "hudson.model.Cause$UserIdCause",
          "shortDescription" : "由用户 admin 启动",
          "userId" : "admin",
          "userName" : "admin"
        }
      ]
    },
    {
      
    },
    {
      "_class" : "jenkins.metrics.impl.TimeInQueueAction",
      "blockedDurationMillis" : 0,
      "blockedTimeMillis" : 0,
      "buildableDurationMillis" : 460548,
      "buildableTimeMillis" : 460548,
      "buildingDurationMillis" : 148436,
      "executingTimeMillis" : 148436,
      "executorUtilization" : 1.0,
      "subTaskCount" : 0,
      "waitingDurationMillis" : 6756,
      "waitingTimeMillis" : 6756
    },
    {
      
    },
    {
      
    },
    {
      
    },
    {
      
    },
    {
      "_class" : "org.jenkinsci.plugins.buildenvironment.actions.BuildEnvironmentBuildAction"
    },
    {
      
    },
    {
      
    }
  ],
  "artifacts" : [
    
  ],
  "building" : false,
  "description" : null,
  "displayName" : "#15",
  "duration" : 148436,
  "estimatedDuration" : 200284,
  "executor" : null,
  "fullDisplayName" : "Deploy_Package_DMZ #15",
  "id" : "15",
  "keepLog" : false,
  "number" : 15,
  "queueId" : 16675,
  "result" : "SUCCESS",
  "timestamp" : 1560568388822,
  "url" : "http://bkci.qa.webex.com/jenkins/job/Deploy_Package_DMZ/15/",
  "builtOn" : "DMZ_TA_1_173.36.202.71",
  "changeSet" : {
    "_class" : "hudson.scm.EmptyChangeLogSet",
    "items" : [
      
    ],
    "kind" : null
  },
  "culprits" : [
    
  ]
}

```  

result or 
```   json
  "fullDisplayName" : "Deploy_Package_DMZ #16",
  "id" : "16",
  "keepLog" : false,
  "number" : 16,
  "queueId" : 16677,
  "result" : null,
  "timestamp" : 1560568702439,
  "url" : "http://bkci.qa.webex.com/jenkins/job/Deploy_Package_DMZ/16/",
  "builtOn" : "DMZ_TA_1_173.36.202.71",
  "changeSet" : {
    "_class" : "hudson.scm.EmptyChangeLogSet",
    "items" : [
      
    ],
    "kind" : null
  },
  "culprits" : [
    
  ]
```





