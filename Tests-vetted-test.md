package com.test.verx;

import java.io.IOException;
import java.net.ServerSocket;
import java.util.List;
import java.util.UUID;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import com.test.model.Customer;
import com.test.verticle.MyFirstVerticle;

import io.vertx.core.DeploymentOptions;
import io.vertx.core.Vertx;
import io.vertx.core.json.Json;
import io.vertx.core.json.JsonObject;
import io.vertx.ext.unit.Async;
import io.vertx.ext.unit.TestContext;
import io.vertx.ext.unit.junit.VertxUnitRunner;

@RunWith(VertxUnitRunner.class)
public class MyFirstVerticleTest {

	private Vertx vertx;
	private int port;

	@Before
	public void setUp(TestContext context) throws IOException {
		vertx = Vertx.vertx();
		ServerSocket socket = new ServerSocket(0);
		port = socket.getLocalPort();
		socket.close();
		DeploymentOptions options = new DeploymentOptions().setConfig(new JsonObject().put("http.port", port));
		vertx.deployVerticle(MyFirstVerticle.class.getName(), options, context.asyncAssertSuccess());
	}

	@After
	public void tearDown(TestContext context) {
		vertx.close(context.asyncAssertSuccess());
	}

	@Test
	public void testMyApplication(TestContext context) {
		final Async async = context.async();

		vertx.createHttpClient().getNow(port, "localhost", "/", response -> {
			response.handler(body -> {
				context.assertTrue(body.toString().contains("Hello"));
				async.complete();
			});
		});
	}

	@Test
	public void testGet1(TestContext context) {
		final Async async = context.async();
		vertx.createHttpClient().getNow(port, "localhost", "/api/get1", response -> {
			response.handler(body -> {
				System.out.println(body.toString());
				context.assertEquals(200, response.statusCode());
				context.assertNotNull(body.toString());
				async.complete();
			});
		});
	}

	@Test
	public void testCount(TestContext context) {
		final Async async = context.async();
		vertx.createHttpClient().getNow(port, "localhost", "/api/getCount", response -> {
			response.handler(body -> {
				System.out.println(body.toString());
				context.assertEquals(200, response.statusCode());
				context.assertTrue(body.toString().contains("Count calculated"));
				async.complete();
			});
		});
	}

	@Test
	public void testGetCustomerByAge(TestContext context) {
		String age = "25";
		final Async async = context.async();
		vertx.createHttpClient().getNow(port, "localhost", "/api/customers/" + age, response -> {
			response.handler(body -> {
				@SuppressWarnings("unchecked")
				List<Customer> customers = Json.decodeValue(body.toString(), List.class);
				System.out.println("Customer List : " + customers);
				System.out.println(body.toString());
				context.assertEquals(200, response.statusCode());
				context.assertEquals(2, customers.size());
				async.complete();

			});
		});
	}

	@Test
	public void testGetCustomerByAge_InputNull(TestContext context) {
		String age = null;
		final Async async = context.async();
		vertx.createHttpClient().getNow(port, "localhost", "/api/customers/" + age, response -> {
			response.handler(body -> {
				context.assertEquals(400, response.statusCode());
				async.complete();

			});
		});
	}

	@Test
	public void checkThatWeCanAdd(TestContext context) {
		Async async = context.async();
		final String json = Json.encodePrettily(new Customer(UUID.randomUUID(), "FirstName", "LastName", 30));
		vertx.createHttpClient().post(port, "localhost", "/api/customers").putHeader("Content-Type", "application/json")
				.putHeader("Content-Length", Integer.toString(json.length())).handler(response -> {
					context.assertEquals(response.statusCode(), 201);
					context.assertTrue(response.headers().get("content-type").contains("application/json"));
					response.bodyHandler(body -> {
						Customer customer = Json.decodeValue(body.toString(), Customer.class);
						context.assertEquals(customer.getFirstname(), "FirstName");
						context.assertEquals(customer.getLastname(), "LastName");
						context.assertEquals(customer.getAge(), 30);
						context.assertNotNull(customer.getId());
						async.complete();
					});
				}).write(json).end();
	}

	@Test
	public void checkThatWeCanUpdate(TestContext context) {
		String age = "31d8d456-3e90-4055-a5f8-9af87767c7b6";
		Async async = context.async();
		final String json = Json.encodePrettily(new Customer(UUID.randomUUID(), "FirstName", "LastName", 30));
		vertx.createHttpClient().put(port, "localhost", "/api/customers/" + age)
				.putHeader("Content-Type", "application/json")
				.putHeader("Content-Length", Integer.toString(json.length())).handler(response -> {
					context.assertEquals(response.statusCode(), 200);
					context.assertTrue(response.headers().get("content-type").contains("application/json"));
					response.bodyHandler(body -> {
						Customer customer = Json.decodeValue(body.toString(), Customer.class);
						context.assertEquals(customer.getFirstname(), "FirstName");
						context.assertEquals(customer.getLastname(), "LastName");
						context.assertEquals(customer.getAge(), 30);
						async.complete();
					});
				}).write(json).end();
	}
	
	@Test
	public void checkThatWeCanUpdate_InputNull(TestContext context) {
		String age = null;
		Async async = context.async();
		final String json = Json.encodePrettily(new Customer(UUID.randomUUID(), "FirstName", "LastName", 30));
		vertx.createHttpClient().put(port, "localhost", "/api/customers/" + age)
				.putHeader("Content-Type", "application/json")
				.putHeader("Content-Length", Integer.toString(json.length())).handler(response -> {
					context.assertEquals(response.statusCode(), 400);
					response.bodyHandler(body -> {
						async.complete();
					});
				}).write(json).end();
	}
	
	@Test
	public void checkThatWeCanUpdate_DataNotFound(TestContext context) {
		String age = "a1254317-d00e-4cf5-9386-304a510480f1";
		Async async = context.async();
		final String json = Json.encodePrettily(new Customer(UUID.randomUUID(), "FirstName", "LastName", 30));
		vertx.createHttpClient().put(port, "localhost", "/api/customers/" + age)
				.putHeader("Content-Type", "application/json")
				.putHeader("Content-Length", Integer.toString(json.length())).handler(response -> {
					context.assertEquals(response.statusCode(), 404);
					response.bodyHandler(body -> {
						async.complete();
					});
				}).write(json).end();
	}


	@Test
	public void checkThatWeCanDelete_DataNotFound(TestContext context) {
		String id = "a1254317-d00e-4cf5-9386-304a510480f1";
		Async async = context.async();
		vertx.createHttpClient().delete(port, "localhost", "/api/customers/"+id)
				.putHeader("Content-Type", "application/json").handler(response -> {
					context.assertEquals(response.statusCode(), 404);
					async.complete();
				}).end();
	}
	
	@Test
	public void checkThatWeCanDelete_InputNull(TestContext context) {
		String id = null;
		Async async = context.async();
		vertx.createHttpClient().delete(port, "localhost", "/api/customers/"+id)
				.putHeader("Content-Type", "application/json").handler(response -> {
					context.assertEquals(response.statusCode(), 400);
					async.complete();
				}).end();
	}
}
