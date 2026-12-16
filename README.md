<div align="center">

# Rafi Khan

**Software engineer · Dhaka, Bangladesh**

Backend systems &nbsp; / &nbsp; Platform modernization &nbsp; / &nbsp; Distributed work

[In production](#in-production) &nbsp;·&nbsp; [Under the hood](#under-the-hood) &nbsp;·&nbsp; [After hours](#after-hours)

</div>

---

```diff
- A nightly workflow measured in hours
+ The same workflow measured in minutes
```

That’s one change I helped a team ship. The part I’m proudest of is what happened on a bad night. If processing stopped halfway through, we could see where it stopped and retry that stage. We’d already fetched the data once. Once was enough.

I’ve spent **10+ years building backend software**. These days my work ranges from deciding how to migrate a live application with the team to figuring out why two workers are waiting on the same row.

## In production

| | |
| :--- | :--- |
| **Platform modernization** | Helped lead a live migration from CodeIgniter to Laravel. I redesigned the reporting pipeline around separate fetch and processing stages and made progress visible to the people operating it. |
| **Multi-tenant SaaS** | Built a TypeScript integration that turns incoming webhooks into contact updates and timeline events. Each customer had their own field mappings, account connections, and subscription. |
| **Go services** | Built an email verification backend with an API, bulk CSV processing, background workers, and usage-based credits. A single lookup and a large upload shared the same billing model. |
| **Commerce engineering** | Worked on storefronts with millions of products, built custom Magento modules, and migrated legacy installations. At that scale, a little extra work per product becomes a very long afternoon. |

## Under the hood

**Three questions I bring to a design review**

> What happens if this runs twice?  
> How will the person on call know where it stopped?  
> Can we ship the first part while the old system is still serving traffic?

<details>
<summary><strong>Open the toolbox</strong></summary>

<br>

| Work | Tools I use |
| :--- | :--- |
| Application backends | PHP · Laravel · Go · TypeScript · Node.js |
| Data & concurrency | MySQL · PostgreSQL · Redis |
| Queues & workers | Laravel Horizon · Asynq · RabbitMQ |
| Infrastructure & observability | AWS · Docker · Linux · Nginx · Grafana |

</details>

## After hours

I experiment with leader election in distributed systems and make short machine-learning lessons in Bangla. My favorite kind of lesson starts with a number small enough to work through by hand.

<!--QUOTE_START-->
> "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." — **Martin Fowler**
<!--QUOTE_END-->
