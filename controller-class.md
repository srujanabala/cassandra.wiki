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
