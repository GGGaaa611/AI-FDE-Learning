# AI FDE Learning Notes

## Lesson 1: GitHub Basics

### What I Learned

1. Repository means project storage.
2. Commit means saving a version.
3. README explains the project.
4. GitHub can track file changes.

## My Progress

- Created my first GitHub repository.
- Updated README.md.
- Viewed commit history.
- Created my first learning notes file.

## Next Learning Goals

- Learn how to edit files on GitHub.
- Learn how to use Python.
- Build my first AI application.

## GitHub Editing Practice

- I learned how to edit files directly on GitHub.

## Lesson 2: AI Fundamentals and Prompt Engineering

### 1. What I Learned

- LLM (Large Language Model): A large language model that generates responses based on learned language patterns and context.
- AI Hallucination: AI may generate information that sounds correct but is inaccurate or unsupported.
- Context: Background information that helps AI understand a task.
- Role: Defines the professional perspective AI should adopt.
- Output Format: Specifies how AI should organize and present results.
- Constraints: Defines rules and limitations AI must follow.
- Verification: Checks whether information and results are accurate and reliable.

### 2. Six Elements of a Good Prompt

1. Role: Tell AI what professional role to adopt.
2. Context: Provide relevant background information.
3. Task: Clearly describe what AI needs to do.
4. Output Format: Specify the expected output format.
5. Constraints: Define what AI must not do.
6. Verification: Require sources and fact-checking.

### 3. Practical Business Application

Practice task: Research potential industrial liquid filter bag importers, wholesalers, and distributors in Saudi Arabia.

Prompt requirements:

- Act as a Saudi Arabia industrial market research consultant.
- Understand the product and target market.
- Identify potential importers, wholesalers, and distributors.
- Present company names, websites, business types, contact details, and development priorities in a table.
- Never invent company names or email addresses.
- Mark unverified information clearly.
- Provide official websites or reliable sources whenever possible.

### 4. Important Lessons

- AI-generated information must be verified.
- Clear context improves the relevance of AI responses.
- Role setting helps AI adopt the appropriate professional perspective.
- Output formats make AI results easier to use.
- Constraints help reduce errors and prevent fabricated information.
- Human confirmation is important before AI makes changes to project files.

### 5. My Learning Progress

- Completed Lesson 1: GitHub Basics.
- Completed Lesson 2: AI Fundamentals and Prompt Engineering.
- Practiced writing structured business prompts independently.
- Learned how to use AI for overseas B2B customer research.

### 6. Next Learning Goals

- Learn how AI handles complex tasks.
- Understand AI tools and their capabilities.
- Learn how to break down business tasks into smaller steps.
- Prepare for practical AI-powered business workflows.


## Lesson 2 — Part 2: Task Decomposition

### 1. What Is Task Decomposition?

Task Decomposition means breaking a complex task into smaller, manageable steps.

It helps AI complete complex projects more accurately and makes workflows easier to test, improve, and automate.

### 2. Three Key Elements of a Task

- **Input:** What information is needed to complete the task?
- **Output:** What result should the task produce?
- **Verification:** How can we check whether the result is correct?

### 3. Task Dependency

Task Dependency means that some tasks must be completed before other tasks can begin.

Example:

1. Search for potential customers.
2. Verify customer information.
3. Send business development emails.

The correct order is important because later tasks depend on the results of earlier tasks.

### 4. Human-in-the-loop

Human-in-the-loop means keeping human review and approval in important parts of an AI workflow.

For overseas customer development:

- AI searches for potential customers.
- AI organizes company information.
- AI assists with initial screening.
- Humans review important information and business relevance.
- Humans approve before official emails are sent.

### 5. Practical Business Application

Project goal: Find 20 potential industrial liquid filter bag importers in Saudi Arabia every week.

Proposed workflow:

1. Research the target market.
2. Search for 20 potential customers.
3. Organize company information.
4. Verify company websites, business activities, and contact details.
5. Classify customers and assign development priorities.
6. Conduct human review.
7. Save qualified customers to the customer list.

### 6. Important Lessons

- Break complex tasks into smaller steps.
- Define the input and expected output of each task.
- Verify AI-generated information before using it.
- Respect task dependencies and execution order.
- Keep human review at important decision points.
- Automation should improve efficiency without removing necessary human control.

### 7. My Learning Progress

- Learned the basic principles of Task Decomposition.
- Understood Input, Output, and Verification.
- Understood Task Dependency.
- Learned the Human-in-the-loop concept.
- Designed a basic AI-powered overseas customer development workflow.
- Completed five task decomposition practice questions correctly.

### 8. Next Learning Goals

- Learn how to design practical AI workflows.
- Understand how AI tools work together.
- Learn how to test and improve an AI workflow.

## Lesson 2: AI Workflow Design, Testing and Debugging

### 1. AI Workflow Design（AI工作流设计）

An AI Workflow is a sequence of tasks that an AI system performs to achieve a goal.

**Three Basic Elements:**

- Trigger（触发条件）: Determines when the workflow starts.
- Input（输入）: Information required before the workflow runs.
- Output（输出）: The final result delivered by the workflow.

### 2. Conditional Logic（条件逻辑）

Conditional Logic allows a workflow to make decisions based on conditions.

Important concepts:

- Condition（条件）
- Branch（分支）
- If / Else（如果 / 否则）
- Conditional Branch（条件分支）
- Multi-branch（多分支）

Example:

- If customer information is valid, continue verification.
- If information is incomplete, send it for human review.
- If information is invalid, reject the customer.

### 3. Human Review（人工审核）

Human-in-the-loop means humans participate in important AI workflow decisions.

- Approve（批准）: Allow the workflow to continue.
- Reject（拒绝）: Stop the corresponding workflow.
- Pending Review（待审核）: Wait for human review.
- Approved（已批准）: Review passed.
- Rejected（已拒绝）: Review rejected.

Only approved customers can proceed to sales email generation.

### 4. Error Handling（异常处理）

Error Handling means identifying and managing errors during workflow execution.

Important concepts:

- Error（错误）
- Retry（重试）
- Fallback（备用方案）
- Failed（失败）
- Error Logging（错误日志记录）

If AI email generation fails:

1. Record the error.
2. Mark the task as Failed.
3. Retry when appropriate.
4. Stop automatic retries after the configured limit.
5. Send the task for human review if it still fails.

### 5. Logging（日志记录）

Logging records important events during workflow execution.

Examples:

- Execution Log（执行日志）
- Error Log（错误日志）
- Status Change（状态变化）

Logs help developers understand what happened and locate problems.

### 6. Workflow Testing（工作流测试）

Important testing concepts:

- Test Case（测试用例）
- Expected Result（预期结果）
- Actual Result（实际结果）
- Pass（测试通过）
- Fail（测试失败）

A test passes when the actual result matches the expected result.

### 7. Debugging（调试）

Debugging means finding and fixing problems in a system.

Important concepts:

- Bug（程序缺陷）
- Root Cause（根本原因）
- Debugging（调试）

Basic debugging process:

1. Identify the problem（发现问题）.
2. Locate the root cause（定位根本原因）.
3. Fix the problem（修复问题）.
4. Test again（重新测试）.

### 8. Data Integrity（数据完整性）

Data Integrity means keeping data accurate, consistent and reliable.

A workflow must not:

- Invent customer information.
- Mark failed tasks as completed.
- Hide rejected or failed records.
- Report unsuccessful tasks as successful.

### 9. Practical Project: AI Customer Development Workflow

Business scenario: Finding potential industrial liquid filter bag customers in Saudi Arabia.

Workflow steps:

1. Trigger: User clicks Start（用户点击开始）.
2. Input: Product, target country, customer type, search quantity and requirements.
3. Search potential customers（搜索潜在客户）.
4. Organize customer data（整理客户资料）.
5. Verify customer information（验证客户信息）.
6. Human review（人工审核）.
7. If Approved, generate sales emails（批准后生成开发信）.
8. If Rejected, mark as Rejected（拒绝后标记已拒绝）.
9. Handle errors and retry when appropriate（处理错误并在适当时重试）.
10. Generate the final customer development report（生成最终客户开发报告）.

### 10. Learning Summary

I learned how to design an AI workflow, define its inputs and outputs, create conditional branches, include human review, handle errors, test workflow behavior and debug problems.

My next goal is to build a practical AI customer development workflow.
