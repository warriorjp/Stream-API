## 1: Tell me about yourself and your journey so far.
**Answer:** 
“Sure. I am a Full-Stack Developer with over 3.5 years of experience, primarily focused on backend development using Java, Spring Boot, 
Spring Cloud, and Microservices.

Currently, I am working with Deutsche Bank in the DWS Asset Management domain. Before joining Deutsche Bank, I worked at Wipro, 
where I started my professional journey and built my foundation in software development.

At Deutsche Bank, I am working on a Model Portfolio Management platform. It is used by portfolio managers to manage model 
portfolios and perform portfolio rebalancing.

From a technical perspective, our application follows a microservices architecture. We have different services such as BFF, 
Calculation, Reference Data, Trade, Database, and Barra services. These services work together to validate portfolio data, 
retrieve market information, calculate portfolio differences, and generate buy or sell recommendations.

My primary contribution has been around backend development and integration, particularly in the Barra optimization workflow.
I worked on integrating the end-to-end Barra API flow, including retrieving optimization requests, uploading portfolio data, 
triggering optimization, handling asynchronous job responses, tracking job status, and retrieving optimized portfolio weights.

I have also worked on improving processing efficiency using Java CompletableFuture and thread pools to support concurrent processing 
of independent operations.

Over the years, I have gained experience in developing REST APIs, integrating multiple services, implementing business logic,
handling exceptions, and working with distributed systems.

Apart from technical development, I also focus on understanding business requirements, coordinating with team members, analysing issues, 
and taking ownership of assigned responsibilities.

At this stage of my career, I want to strengthen my technical expertise while gradually growing towards a role where I can contribute 
to system design, technical decisions, and overall project delivery.”

## 2. How do you handle conflicts within your team?
**Answer:** 
I stay calm, understand both sides without taking sides, encourage open communication, and help the team reach common ground. I always remind everyone that we're working toward the same business goal.

## 3: Describe a time you managed a difficult stakeholder.
**Answer:** 
“One example I can share is a production issue related to ESG data uploads in our Model Portfolio Management platform.

Situation:

In our application, we have a scheduler that runs daily at 2 AM GMT. It calls a Planeta endpoint to fetch portfolio configurations set up by portfolio managers. These configurations contain ESG attributes, exclusions, and other portfolio-related information required for the Barra optimization workflow.

One day, I noticed that ESG uploads for all the portfolios were being marked as ‘Not Applicable’ on the UI. As a result, the ESG data was not getting uploaded, which could lead to incorrect information being used during portfolio rebalancing.

Task:

Since this was a production issue affecting multiple portfolios, my immediate responsibility was to identify the root cause, restore the expected functionality, and coordinate with the Planeta team because they owned the endpoint providing the portfolio configuration.

Action:

I started by analysing the production logs and comparing the API request and response payloads with the previous working behaviour.

During the investigation, I found that the ESG attributes were previously received inside the strategyAttribute array, but the response structure had changed and the attributes were now coming inside the groupOfStrategyAttribute array.

Our existing mapping logic was only reading the original array. Because of this, the ESG values were mapped as null, and the application displayed them as ‘Not Applicable’.

Since this was impacting production, I prioritised a quick fix. I updated the mapping logic to handle ESG attributes from both arrays, so the application could correctly process the data regardless of which array contained the attributes.

At the same time, I connected with the Planeta team to understand why the response structure had changed, what had caused the change, and why our team had not been informed about it.

I explained the production impact, shared the relevant payload differences, and worked with them to investigate the underlying change.

Result:

We addressed the mapping issue so that ESG attributes could be processed from either response structure, preventing the application from incorrectly treating those values as unavailable.

It also highlighted the importance of communication and backward compatibility when making changes to APIs consumed by multiple teams.

My key learning was that handling a production issue is not just about fixing the code. It is equally important to communicate with dependent teams, understand the root cause, and ensure similar issues are avoided in the future.”
Likely follow-up questions

### 1. Why did you support both arrays instead of changing the existing mapping?

“Because the immediate priority was to restore production functionality without breaking compatibility with the existing response structure. Supporting both arrays allowed the application to handle the old and new payload formats.”

## 4. How do you prioritize tasks?
**Answer:** 
I prioritize based on business impact, urgency, dependencies, and effort. I communicate with stakeholders to clarify priorities, start high-impact work early, and raise risks proactively.

## 5. Tell me about a challenging project.
**Answer:** 
“One of the most challenging and exciting assignments I worked on was integrating the Barra Portfolio Optimization workflow into our Model Portfolio Management platform.

The objective was to automate the portfolio optimization process by integrating our application with the Barra service. This involved retrieving optimization requests from Planeta, uploading the required portfolio data, triggering the optimization process, tracking its status, and finally retrieving the optimized portfolio weights for further calculations.

The main challenge was handling multiple portfolios and their data uploads efficiently.

For each portfolio, we had to upload multiple types of information, such as holdings, benchmark data, ESG information, exclusions, and other optimization inputs. These uploads were independent, so performing them sequentially would increase the overall processing time.

At that point, I was not very experienced with multithreading and asynchronous programming, so designing this flow was a challenging learning experience for me.

I started by understanding the complete business flow and breaking the implementation into smaller steps. I explored Java's CompletableFuture and thread pools to execute independent upload operations concurrently.

Another important challenge was managing the asynchronous execution properly. We needed to collect the results of all the upload operations, ensure that the required uploads were successful, and only then trigger the Barra optimization API.

After triggering optimization, Barra returned a Job ID because the optimization process was asynchronous. We had to track the job status and retrieve the optimized portfolio weights once the job was completed.

Apart from the technical implementation, I was also responsible for coordinating with the Barra team to understand their API contracts, required payload structures, response formats, and integration dependencies.

The result was that we successfully implemented the end-to-end Barra integration workflow, including concurrent data uploads, asynchronous job tracking, and retrieval of optimized portfolio weights. This automated an important part of the model portfolio optimization process and improved processing efficiency.

Personally, this assignment helped me gain practical experience with Java concurrency, asynchronous programming, external API integrations, and cross-team coordination.

The biggest takeaway for me was that when working on a challenging feature, it is important to understand the complete business flow first, break the problem into smaller components, and then choose the right technical approach.”

### 1. Why did you use CompletableFuture instead of normal threads?

“I used CompletableFuture because we had multiple independent upload operations for each portfolio, such as holdings, benchmark, ESG, and exclusions.

Executing them sequentially would increase the overall processing time. By using CompletableFuture, we could execute these independent operations concurrently.

Compared with manually creating threads, CompletableFuture provides a higher-level way to manage asynchronous tasks, combine their execution, wait for completion, and handle exceptions.

It also helped us coordinate the workflow because we needed all required uploads to complete successfully before triggering Barra optimization.”

### 2. How did you ensure all uploads completed before triggering optimization?

“We used CompletableFuture.allOf() to coordinate the independent upload operations.

We initiated the required uploads concurrently and collected their CompletableFuture instances. Then we used allOf() to wait until all the upload operations completed.

Only after successful completion of all required uploads did we proceed to trigger the Barra optimization API.

We also needed exception handling because if any mandatory upload failed, we should not trigger optimization with incomplete portfolio data.”
