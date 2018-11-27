package com.javasampleapproach.cassandra.controller;

import java.util.ArrayList;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import com.javasampleapproach.cassandra.model.Customer;
import com.javasampleapproach.cassandra.repository.CustomerRepository;

import reactor.core.Disposable;

@RestController
public class CustomerController {
	
	@Autowired
	CustomerRepository customerRepository;
	
	@GetMapping("/get/customerByName/{name}")
	public List<String> getName(@PathVariable("name")final String name) {
		System.out.println("starting findAll");
		List<String> customers = new ArrayList();
		customerRepository
	        .findAll()
	        .log()
	        .map(Customer::getLastname)
	        //.subscribe(l -> customers.add(l) );
	        .subscribe(customers::add);
		return customers;
	}
	
	/*@GetMapping("/get/customerByAge/{age}")
	public List<Customer> getAge(@PathVariable("age")final Integer age) {
		return customerRepository.findCustomerHasAgeGreaterThan(age);
	}
	
	@PostMapping("insertCustomer")
	public Customer insertCustomer(@RequestBody Customer customer) {
		customer.setId(UUID.randomUUID());
		return customerRepository.save(customer);		
	}*/

}

————11————————————————————-//——

package com.javasampleapproach.cassandra.controller;

import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

import com.javasampleapproach.cassandra.model.Customer;
import com.javasampleapproach.cassandra.repository.CustomerRepository;

import reactor.core.publisher.Mono;

@RestController
public class CustomerController {
	
	@Autowired
	CustomerRepository customerRepository;
	
	@GetMapping("/get/customers")
	public List<Customer> getAllCustomers() {
		System.out.println("starting findAll");
		List<Customer> customers = new ArrayList<>();
		customerRepository
	        .findAll()
	        .log()
	        //.map(Customer::getLastname)
	        //.subscribe(l -> customers.add(l) );
	        .subscribe(customers::add);
		return customers;
	}
	
	@GetMapping("/get/customerByAge/{age}")
	public List<Customer> getAge(@PathVariable("age")final Integer age) throws InterruptedException {
		List<Customer> customerList = new ArrayList<>();
		customerRepository
			.findCustomerHasAgeGreaterThan(age)
			.log()
			.doFinally(cust -> System.out.println("Executing doFinally"))
			.doOnNext(cust -> {
				System.out.println("Executing doOnNext");
				cust.setFirstname("test");
			})
			.doOnSubscribe(cust -> System.out.println("Executing doOnSubscribe"))
			.doOnEach(cust -> System.out.println("Executing doOnEach"))
			.doOnError(cust -> System.out.println("Executing doOnError"))
			//.subscribe(customerList::add);
			.subscribe(customer -> {
				System.out.println(customer);
				customerList.add(customer);
				System.out.println(customerList);
			});
		//Thread.sleep(2000);
		customerList.forEach(System.out::println);
		System.out.println("Done.");
		return customerList;
	}
	
	@PostMapping("saveCustomer")
	public Mono<Customer> saveCustomer(@RequestBody Customer customer) {
		customer.setId(UUID.randomUUID());
		return customerRepository.save(customer);		
	}
	
	@PostMapping("insertCustomer")
	public Mono<Customer> insertCustomer(@RequestBody Customer customer) {
		customer.setId(UUID.randomUUID());
		return customerRepository.insert(customer);	
	}
	
	@GetMapping("customers/count")
	public Mono<Long> getCustomerCount() {
		return customerRepository.count();
	}

}



