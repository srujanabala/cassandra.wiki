package com.javasampleapproach.cassandra.repository;

import org.springframework.data.cassandra.repository.Query;
import org.springframework.data.cassandra.repository.ReactiveCassandraRepository;
import org.springframework.stereotype.Repository;

import com.javasampleapproach.cassandra.model.Customer;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Repository
public interface CustomerRepository extends ReactiveCassandraRepository<Customer, String> {
	
	@Query(value="SELECT * FROM customer WHERE firstname=?0 ALLOW FILTERING")
	Flux<Customer> findByFirstname(String firstname);

	@Query("SELECT * FROM customer WHERE age > ?0 ALLOW FILTERING")
	Flux<Customer> findOneCustomerHasAgeGreaterThan(int age);
	
	@Query(value="SELECT * FROM customer WHERE firstname=?0 ALLOW FILTERING")
	Mono<Customer> findOneByFirstname(final String firstName);

}