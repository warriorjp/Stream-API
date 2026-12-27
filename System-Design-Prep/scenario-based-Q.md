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

**Q. What is Cache Penetration?**

Cache Penetration occurs when requests repeatedly ask for data that does not exist in the database.

Example:
GET Employee 999999
        |
        v
    Redis MISS
        |
        v
    MySQL MISS
        |
        v
     Return 404


If thousands of requests ask for the same nonexistent employee, they repeatedly hit the database.

Solutions:
1. Cache negative results (for example, a short-lived not-found marker).
2. Use Bloom filters to check whether an item might exist.
3. Validate requests.
4. Apply rate limiting.

**Q. What is Cache Avalanche?**
Cache Avalanche happens when many cache entries expire at approximately the same time, causing a sudden increase in database requests.

Example:

Imagine 50,000 keys all have the same expiry time.
50,000 keys expire
        |
        v
Large number of cache misses
        |
        v
Database load increases suddenly


Solutions:
- Add random TTL (jitter).
- Avoid setting identical expiry times for all keys.
- Use proactive cache warming.
- Apply rate limiting and database protection.
  
**Q. Difference between Stampede, Penetration and Avalanche?**

Problem	Cause	Solution
Stampede	Many requests for one expired popular key	Locking, request coalescing
Penetration	Requested data does not exist	Negative caching, Bloom filter
Avalanche	Many keys expire together	TTL jitter, cache warming

**Q. What is TTL jitter?**

TTL jitter means adding a random variation to the cache expiration time.

Instead of every key expiring after exactly 10 minutes, use a range such as 8–12 minutes.

This reduces the likelihood that many keys expire simultaneously.
