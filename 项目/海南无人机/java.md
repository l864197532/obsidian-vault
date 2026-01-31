~~~java


message QueryEventAndTaskReq{  
    repeated string eventId = 1;  
    repeated string taskId = 2;  
}  
  
message QueryEventAndTaskResp{  
  repeated NameInfo event= 1;  
  repeated NameInfo task= 2;  
}  
  
message NameInfo{  
  string id=1;  
  string name=2;  
}


rpc queryEventAndTask (QueryEventAndTaskReq) returns (QueryEventAndTaskResp){  
    option (google.api.http) = {  
        post: "/HuanyuAlphaEventService/queryEventAndTask"  
        body: "*"  
    };  
};


@Override  
public QueryEventAndTaskResp queryEventAndTask(QueryEventAndTaskReq queryEventAndTaskReq) {  
    return eventService.queryEventAndTask(queryEventAndTaskReq);  
}
QueryEventAndTaskResp queryEventAndTask(QueryEventAndTaskReq queryEventAndTaskReq);
@Override  
public QueryEventAndTaskResp queryEventAndTask(QueryEventAndTaskReq queryEventAndTaskReq) {  
    ProtocolStringList eventIdList = queryEventAndTaskReq.getEventIdList();  
    ProtocolStringList taskIdList = queryEventAndTaskReq.getTaskIdList();  
    List<NameInfo> eventNameInfoList = new ArrayList<>();  
    List<NameInfo> taskNameInfoList = new ArrayList<>();  
    if (!eventIdList.isEmpty()) {  
        eventNameInfoList = tbEventDAO.lambdaQuery()  
                .in(TbEventDO::getEventId, eventIdList)  
                .list().stream().map(eventDO -> NameInfo.newBuilder()  
                        .setId(String.valueOf(eventDO.getEventId()))  
                        .setName(eventDO.getEventName()).build()).collect(Collectors.toList());  
    }  
    if (!taskIdList.isEmpty()) {  
        taskNameInfoList = tbTaskDAO.lambdaQuery()  
                .in(TbTaskDO::getTaskId, taskIdList)  
                .list().stream().map(taskDO -> NameInfo.newBuilder()  
                        .setId(String.valueOf(taskDO.getTaskId()))  
                        .setName(taskDO.getTaskName()).build()).collect(Collectors.toList());  
    }  
    return QueryEventAndTaskResp.newBuilder()  
            .addAllEvent(eventNameInfoList)  
            .addAllTask(taskNameInfoList).build();  
}




