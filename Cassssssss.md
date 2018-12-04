router.get("/api/getCount").handler(this::getCustomerTableCount);
        
  router.get("/api/allCustomers").handler(this::getAllCustomers);

*******************************

    private void getCustomerTableCount(RoutingContext routingContext) {    	
    	ResultSetFuture rs = session.executeAsync(
    			"SELECT COUNT(*) FROM CUSTOMER"
    			);
    	Futures.addCallback(rs, new FutureCallback<ResultSet>() {

			@Override
			public void onSuccess(ResultSet result) {
				System.out.println("Total number of records : "+ result.all());

ystem.out.println("Co-ordinator : "+ result.getExecutionInfo().getQueriedHost().toString());
				routingContext.response()
		        .setStatusCode(200)
		        .putHeader("content-type", "application/json; charset=utf-8")
		        .end(Json.encodePrettily("Count calculated"));
				
			}

			@Override
			public void onFailure(Throwable t) {
				// TODO Auto-generated method stub
				
			}
		});
		
	}

Zzzxxcvvbjjjjjhhhbhbbbhhhhh

    private void getAllCustomers(RoutingContext routingContext) {    	
    	ResultSetFuture rs = session.executeAsync(
    			"SELECT * FROM CUSTOMER"
    			);
    	Futures.addCallback(rs, new FutureCallback<ResultSet>() {

			@Override
			public void onSuccess(ResultSet result) {
				System.out.println("Result : "+ result.all());
				routingContext.response()
		        .setStatusCode(200)
		        .putHeader("content-type", "application/json; charset=utf-8")
		        .end(Json.encodePrettily(result.all().size()));
				
			}

@Override
			public void onFailure(Throwable t) {
				// TODO Auto-generated method stub
				
			}
		});
		
	}
