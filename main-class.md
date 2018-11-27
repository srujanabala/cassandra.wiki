package com.javasampleapproach.cassandra;

import java.util.UUID;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.support.AbstractApplicationContext;

import com.javasampleapproach.cassandra.model.Customer;
import com.javasampleapproach.cassandra.repository.CustomerRepository;

@SpringBootApplication
public class SpringDataCassandraApplication implements CommandLineRunner {

	@Autowired
	CustomerRepository customerRepository;
	
	@Autowired 
	private AbstractApplicationContext context;

	public static void main(String[] args) {
		SpringApplication.run(SpringDataCassandraApplication.class, args);
	}

	@Override
	public void run(String... args) throws Exception {
		clearData();
		saveData();
		lookup();
	}

	public void clearData() {
		customerRepository.deleteAll();
	}

	public void saveData() {
		System.out.println("===================Save Customers to Cassandra===================");
		final Customer cust_1 = new Customer(UUID.randomUUID(), "Peter", "Smith", 20);
		final Customer cust_2 = new Customer(UUID.randomUUID(), "Mary", "Taylor", 25);
		final Customer cust_3 = new Customer(UUID.randomUUID(), "Peter", "Brown", 30);
		final Customer cust_4 = new Customer(UUID.randomUUID(), "Lauren", "Taylor", 20);
		final Customer cust_5 = new Customer(UUID.randomUUID(), "Lauren", "Flores", 45);
		final Customer cust_6 = new Customer(UUID.randomUUID(), "Peter", "Williams", 20);
		
		customerRepository.insert(cust_1).subscribe();

		// save customers to ElasticSearch
		//customerRepository.save(cust_1);
		customerRepository.save(cust_2);
		customerRepository.save(cust_3);
		customerRepository.save(cust_4);
		customerRepository.save(cust_5);
		customerRepository.save(cust_6);
	}

	public void lookup() {
		System.out.println("starting findAll");
		customerRepository
	        .findAll()
	        .log()
	        .map(Customer::getLastname)
	        .subscribe(l -> System.out.println("findAll: " + l));
	    System.out.println("starting findByKeyFirstName");
		//System.out.println("===================Lookup Customers from Cassandra by Firstname===================");
		//List<Customer> peters = customerRepository.findByFirstname("Peter");
		//peters.forEach(System.out::println);

		//System.out.println("===================Lookup Customers from Cassandra by Age===================");
		//List<Customer> custsAgeGreaterThan25 = customerRepository.findCustomerHasAgeGreaterThan(25);
		//custsAgeGreaterThan25.forEach(System.out::println);
		
		customerRepository
        .findByFirstname("Peter")
        .log()
        .map(Customer::getFirstname)
        .subscribe(l -> System.out.println("findByKeyFirstName: " + l));
         System.out.println("starting findOneByKeyFirstName");
         customerRepository
         .findOneByFirstname("Mary")
         .log()
         .map(Customer::getFirstname)
         .subscribe(l -> System.out.println("findOneByKeyFirstName: " + l));
	}
}

