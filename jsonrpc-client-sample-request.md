function jsonrpctest(){
					var encodedData = JSON.stringify ( {
    "jsonrpc": "2.0",
    "method": "getAllProjects",
    "params": {},
    "id": 1
} ); 

					$.ajax({
         url:'http://wwwin-amp.cisco.com/taskboard/jsonrpc.php', 
        method:'POST',
        crossDomain:true,
        async:false,
		data:encodedData,
		dataType:'json',
        beforeSend: function (xhr) {
             xhr.setRequestHeader ("X-API-Auth", "anNvbnJwYzpjYmEyMTA3ZDkzMzQ5NWJkODc0MjFhYThiMDM0ZTZhYzlkYzBlZjM0NGNhYjc5ZWQ3ZjUxOTdiYTRkNDg=");
        },
        success:function(data){
            console.log("Received data");
			console.log(data);
        }
    });
				}