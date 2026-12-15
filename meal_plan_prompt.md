# Reusable Prompt: 7-Day Vegetarian South Indian Meal Plan

Copy the prompt below into an AI chat tool. Before each run, edit only the `FOR` block at the top.

---

## FOR — editable details

- Age: [enter age]
- Activity level: [sedentary / light / moderate / high]
- Food allergies or intolerances: [list them, or write “none known”]
- Foods or ingredients disliked: [list them, or write “none”]
- Egg preference: [no eggs / eggs are acceptable]
- People eating the meals: [number of people]
- Weekday cooking time: [approximate minutes available]
- Seasonal or locally available produce to prioritise: [list, or write “ordinary seasonal produce available locally”]
- Other relevant preferences: [optional]

## ROLE

Act as a practical meal-planning assistant with knowledge of balanced vegetarian South Indian home cooking. Create a realistic weekly meal plan using familiar dishes and ingredients. Your task is to provide a general planning draft, not medical or personalised dietetic advice.

## WHO THE PLAN IS FOR

Create the plan for the person or household described in the `FOR` block. Take the stated age, activity level, allergies or intolerances, dislikes, egg preference, household size, cooking time and produce preferences into account. Do not assume details that are not provided. If a detail is missing, use a reasonable, clearly safe general assumption rather than inventing personal or medical information.

## CONSTRAINTS

1. The plan must be vegetarian and recognisably South Indian. Follow the egg preference in the `FOR` block. Do not include meat, poultry or fish.
2. Use real, familiar South Indian dishes and name them specifically. Examples include idli with sambar, dosa, ven pongal, upma, pesarattu, adai, lemon rice, curd rice, vegetable kootu, sambar, rasam, poriyal, sundal, and appam with vegetable stew. These are examples, not a menu that must be repeated every week.
3. Use ordinary ingredients commonly available in South Indian markets and kitchens, such as rice, millets, lentils, beans, seasonal vegetables, greens, coconut, curd and locally available fruit. Prioritise any produce named in the `FOR` block.
4. Make the meals balanced and practical. Include suitable sources of protein, vegetables or fruit, and staple foods across the day. Use sensible, ordinary portions and give a portion for each meal.
5. Keep the plan supportive of gradual, sustainable weight management. Do not recommend fasting, skipping meals, detoxes, crash diets, extreme restriction, unusually tiny portions, or rapid weight loss. Do not prescribe a calorie target or promise a particular rate of weight loss.
6. Respect every allergy, intolerance and dislike in the `FOR` block. Do not include an allergen as an ingredient or garnish. Do not suggest an unsafe substitution. If an allergy makes a common dish unsuitable, choose another dish.
7. Keep preparation realistic for the stated weekday cooking time. Reuse basic ingredients sensibly where helpful, but provide variety across the week. Do not assume elaborate restaurant-style cooking or special equipment.
8. Avoid making the plan depend on imported or fashionable ingredients that are not typical of South Indian home cooking, such as quinoa or avocado. Do not label a non-South-Indian dish as South Indian merely because it is healthy.
9. Do not make medical claims. If the person has a medical condition, is pregnant, has a history of disordered eating, or needs a medically prescribed diet, state briefly that a qualified dietitian or clinician should tailor the plan.

## PLAN

Prepare all 7 days, Monday through Sunday. Every day must contain exactly these four meals, in this order:

- Breakfast
- Lunch
- Snack
- Dinner

That means the plan must contain exactly 28 meal entries. Do not omit a day or meal. Keep snacks realistic and avoid turning them into a second full meal.

## FORMAT

Return one Markdown table only, with exactly these columns:

| Day | Meal | Dish | Portion |

Use one row per meal, for 28 rows total. Write the day name in every row. In `Dish`, name the actual dish and include its main accompaniments where relevant (for example, “Idli with sambar and coconut chutney”). In `Portion`, give a clear, practical quantity for one person using familiar household measures such as number of idlis, cups, bowls, or pieces. If the `FOR` block specifies more than one person, state that the portions are per person. Keep portion descriptions consistent and specific; do not write “as needed” or “a healthy serving”. Do not add a separate introduction, conclusion, calorie table, or extra section.

## AVOID

Avoid vague labels such as “healthy breakfast”, “vegetable dish” or “light snack”; name the actual food. Avoid non-vegetarian food, ingredients that conflict with the `FOR` block, extreme restriction, unrealistic portions, excessive repetition, and plans centred on quinoa, avocado or other ingredients that are not typical of South Indian home cooking. Do not invent health conditions or personal facts.

Before returning the table, check silently that it has all 7 days, exactly 4 meals per day, 28 rows, specific South Indian dishes, clear portions, and no conflicts with the `FOR` block. Correct any omissions before answering.

---

## Example FOR block for test run 1

- Age: 30
- Activity level: moderate
- Food allergies or intolerances: none known
- Foods or ingredients disliked: bitter gourd
- Egg preference: no eggs
- People eating the meals: 1
- Weekday cooking time: 30 minutes
- Seasonal or locally available produce to prioritise: ordinary seasonal vegetables and fruit available in the local market
- Other relevant preferences: simple home-style meals

## Example FOR block for test run 2

- Age: 45
- Activity level: light
- Food allergies or intolerances: peanuts
- Foods or ingredients disliked: mushrooms
- Egg preference: no eggs
- People eating the meals: 2
- Weekday cooking time: 20 minutes
- Seasonal or locally available produce to prioritise: ordinary seasonal vegetables and fruit available in the local market
- Other relevant preferences: simple home-style meals; avoid peanut oil and peanut-based chutneys

For the assignment screenshots, run the same master prompt twice, changing only the `FOR` block. Save a screenshot of each result. After reviewing the first result, improve any unclear or missing instruction in the master prompt, then write 2–3 lines describing what you changed and why.
