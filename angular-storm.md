
# angular-storm - alpha 0.0.1
##### [plunker](http://plnkr.co) - not released **|** clone and [build](#build) **|** `$ bower install angular-storm` **|** [regular],[minified],[zip]
___
## storm = store + orm
a consistent configurable api for access, management, modification and persistence of your related restful models

turns this: (model definition and configuration)
```javascript 
angular.module('myApp',[]).config(function(stormConfigProvider){
	var t = stormConfigProvider.propertyTypes;
    stormConfigProvider.setup({
								  key:"ID"							 		
							  });
    stormConfigProvider.define([{
            model: 'TaskList',
			properties:[
				['Name',t.Scalar, {required: true, maxLength: 40}],
				'Description', // implicitly t.Scalar no validation
            	['Tasks',t.Collection,{nested:true, eager:true}]         
			]            
        },{
            model: 'Task',
			properties:[
				['Name',t.Scalar, {required: true}],
	            ['TaskListID',t.foreignKey'],
    	        ['DoneTime',t.Date]
			]
                        
        }]); 
}); 
```
into this: (api for data access)
```javascript
angular.module('myApp').controller('myCtrl',function($scope,storm){        
    //get all tasklists... Tasks=>eager==true => subsequently get all tasks belonging to a tasklist
	storm.TaskLists.get();
	$scope.taskLists = storm.TaskLists;  
});
// a model api for your controllers
```
and this: (your view)
```html
<div data-ng-controller='myCtrl'>
    <ul ng-repeat="taskList in taskLists | list">{{taskList.Name}}
        <li ng-repeat="task in taskList | list">{{task.Name}}</li>
    </ul>
</div>
```