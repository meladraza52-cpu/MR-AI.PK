<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Free AI App</title>
    <style>
        body { font-family: sans-serif; display: flex; flex-direction: column; align-items: center; background: #f4f4f9; }
        .container { background: white; padding: 2rem; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); margin-top: 50px; }
        input { padding: 10px; width: 250px; border: 1px solid #ddd; border-radius: 5px; }
        button { padding: 10px 20px; background: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer; }
        #result { margin-top: 20px; max-width: 300px; }
    </style>
</head>
<body>
    <div class="container">
        <h2>AI Idea Generator</h2>
        <input type="text" id="userInput" placeholder="Enter a topic...">
        <button onclick="generateAI()">Generate</button>
        <div id="result"></div>
    </div>

    <script>
        function generateAI() {
            const input = document.getElementById('userInput').value;
            const resultDiv = document.getElementById('result');
            resultDiv.innerHTML = "Processing...";
            
            // This is a simulation. To make it real, you would connect to an API like OpenAI or HuggingFace.
            setTimeout(() => {
                resultDiv.innerHTML = `<strong>AI Suggestion:</strong> How about a startup called "${input}ly" that uses AI to solve daily tasks?`;
            }, 1000);
        }
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Free AI App</title>
    <style>
        body { font-family: sans-serif; display: flex; flex-direction: column; align-items: center; background: #f4f4f9; }
        .container { background: white; padding: 2rem; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); margin-top: 50px; }
        input { padding: 10px; width: 250px; border: 1px solid #ddd; border-radius: 5px; }
        button { padding: 10px 20px; background: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer; }
        #result { margin-top: 20px; max-width: 300px; }
    </style>
</head>
<body>
    <div class="container">
        <h2>AI Idea Generator</h2>
        <input type="text" id="userInput" placeholder="Enter a topic...">
        <button onclick="generateAI()">Generate</button>
        <div id="result"></div>
    </div>

    <script>
        function generateAI() {
            const input = document.getElementById('userInput').value;
            const resultDiv = document.getElementById('result');
            resultDiv.innerHTML = "Processing...";
            
            // This is a simulation. To make it real, you would connect to an API like OpenAI or HuggingFace.
            setTimeout(() => {
                resultDiv.innerHTML = `<strong>AI Suggestion:</strong> How about a startup called "${input}ly" that uses AI to solve daily tasks?`;
            }, 1000);
        }
    </script>
</body>
</html>
8
