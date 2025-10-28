---
tags: WIP
---
--- 

Creation date: Monday 13th May 2024 11:28:22 
Modification date: Monday 3rd June 2024 11:09:38 

---

# Definition

A small group of data taken for a [[Population]], they are obtained by the different [[Sampling#Types|Sampling Types]].


# Important Concepts

## Populational Proportion($p$)

The amount of people in the sample which yielded a "Success" in the question, the person which yield a "Failure" is represented as $q$, and is calculated as $1-p$

## Interval of Confidence ($IC$)

An Interval of Confidence is associated with a level of confidence. 

## Level of Confidence ($LC$)

Also known as coefficient of confidence or grade of confidence, the level of confidence gives us a rate of success of a procedure that is utilized to make the Interval of Confidence.

The level of confidence is expressed as the probability $1-\alpha$, where $\alpha$ is the complement of the level of confidence, that is to say,$1-LC$.

## Critical Value ($Z_{\alpha/2}$)


## Margin of Error 

In order to calculate the error of the populational proportion, we use the following formula:
$$
E = Z_{\alpha/2}\sqrt{\frac{pq}{n}}
$$

This quantity represents the difference of the population proportion of the sample when compared to the true proportion of the population.


## Sample Size

In order to find the sample size from other quantities of the sample, we use the following formula:
$$
n = \frac{pqZ_{\alpha/2}^2}{E^2}
$$


| Level of Confidence | $\alpha$ | $\alpha/2$ | $1-(\alpha/2)$ | Critical Value |
| ------------------- | -------- | ---------- | -------------- | -------------- |
| 90%                 | 0.1      | 0.05       | 0.95           | 1.64           |
| 95%                 | 0.05     | 0.025      | 0.975          | 1.96           |
| 99%                 | 0.01     | 0.005      | 0.995          | 2.58           |
|                     |          |            |                |                |


# Formulae

