**Question:** Suppose Employee 101 is stored in Redis and MySQL. A user updates the employee's name in MySQL, but the application does not invalidate Redis. What problem can occur?
- Redis may return stale (old) employee data.
  
There are three common approaches:
1. Cache Invalidation (Most common with Cache-Aside)
- After successfully updating the database, delete the old cache entry.
  
public Employee updateEmployee(int id, Employee employee) {

    // Update database first
    Employee updatedEmployee = employeeRepository.save(employee);

    // Invalidate old cache
    redisTemplate.delete("employee:" + id);

    return updatedEmployee;
}


What happens next?
1. User updates Employee 101.
2. MySQL gets updated.
3. Redis key employee:101 is deleted.
4. Next GET request checks Redis.
5. Cache miss occurs.
6. Latest employee data is fetched from MySQL and stored in Redis.
   
**2. TTL (Time To Live)**

- Set an expiry time for every cache entry.
 redisTemplate.opsForValue().set(
    "employee:101",
    employee,
    10,
    TimeUnit.MINUTES
 );


- After 10 minutes, Redis automatically expires the key.

- Even if invalidation is missed, stale data will not remain indefinitely. However, stale data can still be served until expiry.

**3. Write-Through Cache**
   
- Whenever an employee is updated, update both the database and cache.
Update Request
      |
      v
Application
      |
      v
Update Database
      |
      v
Update Redis Cache


- This keeps the cache refreshed, but requires coordination to handle partial failures.
