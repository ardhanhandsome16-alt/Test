<!doctype html>
<html lang="en" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>English E-Worksheet</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="/_sdk/data_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800&amp;display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
    }
    
    html, body {
      height: 100%;
    }

    body {
      font-family: 'Nunito', sans-serif;
    }
    
    .gradient-bg {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
    }
    
    .card-shadow {
      box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
    }
    
    .btn-bounce:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    }
    
    .btn-bounce {
      transition: all 0.3s ease;
    }
    
    .fade-in {
      animation: fadeIn 0.5s ease-out;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    .quiz-option {
      transition: all 0.2s ease;
    }
    
    .quiz-option:hover {
      transform: scale(1.02);
    }
    
    .correct-answer {
      background: linear-gradient(135deg, #10b981, #059669) !important;
      color: white !important;
    }
    
    .wrong-answer {
      background: linear-gradient(135deg, #ef4444, #dc2626) !important;
      color: white !important;
    }
    
    .material-card {
      background: white;
      border-radius: 16px;
      padding: 24px;
      margin-bottom: 20px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
    }
    
    .matched {
      background: linear-gradient(135deg, #10b981, #059669) !important;
      color: white !important;
      border: none !important;
    }

    .quiz-completed {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .quiz-locked {
      background: linear-gradient(135deg, #d1d5db, #9ca3af) !important;
      color: #6b7280 !important;
    }

    #app {
      width: 100%;
      height: 100%;
      overflow: auto;
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
 </head>
 <body class="h-full">
  <div id="app" class="h-full w-full overflow-auto gradient-bg"><!-- Confirmation Modal -->
   <div id="confirmation-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden flex items-center justify-center z-50">
    <div class="bg-white rounded-3xl p-8 max-w-md w-full mx-4 card-shadow fade-in text-center">
     <div class="text-5xl mb-4">
      ❓
     </div>
     <h2 class="text-2xl font-bold text-gray-700 mb-4">Are you sure you want to submit?</h2>
     <p class="text-gray-600 mb-6">Check your answers before submitting!</p>
     <div class="flex gap-3"><button onclick="cancelConfirm()" class="flex-1 bg-gray-300 text-gray-700 font-bold py-3 rounded-xl hover:bg-gray-400 transition-colors btn-bounce"> Back </button> <button onclick="confirmSubmit()" class="flex-1 bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 rounded-xl hover:shadow-lg btn-bounce"> Yes, Submit </button>
     </div>
    </div>
   </div><!-- Thank You Modal -->
   <div id="thankyou-modal" class="fixed inset-0 bg-black bg-opacity-50 hidden flex items-center justify-center z-50">
    <div class="bg-white rounded-3xl p-8 max-w-md w-full mx-4 card-shadow fade-in text-center">
     <div class="text-6xl mb-4 animate-bounce">
      🎉
     </div>
     <h2 class="text-3xl font-bold text-purple-600 mb-3">Thank You!</h2>
     <p class="text-gray-600 text-lg mb-2">Excellent job completing the quiz!</p>
     <div class="bg-gradient-to-r from-purple-100 to-pink-100 rounded-2xl p-4 my-4">
      <p class="text-gray-700 font-semibold" id="thankyou-score-text">Your Score: Loading...</p>
     </div>
     <p class="text-gray-500 text-sm mb-6">Your score has been saved to the admin dashboard.</p><button onclick="closeThankyouAndReturn()" class="w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 rounded-xl btn-bounce"> Finish </button>
    </div>
   </div><!-- Page 1: Student Login -->
   <div id="page-student-login" class="min-h-full flex items-center justify-center p-4 fade-in">
    <div class="bg-white rounded-3xl card-shadow p-8 w-full max-w-md text-center">
     <div class="mb-6">
      <div class="text-6xl mb-4" id="logo-display">
       📚
      </div>
      <h1 id="app-title" class="text-3xl font-extrabold text-purple-600 mb-2">English E-Worksheet</h1>
      <p id="tagline-display" class="text-gray-500">Learn English in a fun way!</p>
     </div>
     <div class="space-y-4">
      <div class="text-left"><label class="block text-sm font-semibold text-gray-600 mb-2" for="student-name">Your Name</label> <input type="text" id="student-name" placeholder="Enter your name" class="w-full px-4 py-3 rounded-xl border-2 border-purple-200 focus:border-purple-500 focus:outline-none transition-colors text-gray-700">
      </div><button onclick="studentLogin()" class="w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce"> 🚀 Start Learning! </button>
     </div>
     <div class="mt-8 pt-6 border-t border-gray-100"><button onclick="showPage('page-admin-login')" class="text-sm text-gray-400 hover:text-purple-500 transition-colors"> Admin </button>
     </div>
    </div>
   </div><!-- Page 2: Admin Login -->
   <div id="page-admin-login" class="min-h-full flex items-center justify-center p-4 hidden">
    <div class="bg-white rounded-3xl card-shadow p-8 w-full max-w-md fade-in"><button onclick="showPage('page-student-login')" class="text-purple-500 mb-4 flex items-center gap-2 hover:text-purple-700 transition-colors"> ← Back </button>
     <div class="text-center mb-6">
      <div class="text-5xl mb-4">
       🔐
      </div>
      <h1 class="text-2xl font-extrabold text-gray-700">Admin Login</h1>
     </div>
     <div class="space-y-4">
      <div class="text-left"><label class="block text-sm font-semibold text-gray-600 mb-2" for="admin-username">Username</label> <input type="text" id="admin-username" placeholder="Enter username" class="w-full px-4 py-3 rounded-xl border-2 border-gray-200 focus:border-purple-500 focus:outline-none transition-colors">
      </div>
      <div class="text-left"><label class="block text-sm font-semibold text-gray-600 mb-2" for="admin-password">Password</label> <input type="password" id="admin-password" placeholder="Enter password" class="w-full px-4 py-3 rounded-xl border-2 border-gray-200 focus:border-purple-500 focus:outline-none transition-colors">
      </div>
      <div id="admin-error" class="text-red-500 text-sm hidden">
       Invalid username or password
      </div><button onclick="adminLogin()" class="w-full bg-gray-700 text-white font-bold py-3 px-6 rounded-xl btn-bounce hover:bg-gray-800"> Login </button>
     </div>
    </div>
   </div><!-- Page 3: Student Home -->
   <div id="page-student-home" class="min-h-full p-4 hidden">
    <div class="max-w-4xl mx-auto fade-in">
     <div class="bg-white rounded-3xl card-shadow p-6 md:p-10 text-center">
      <div class="text-6xl mb-4">
       👋
      </div>
      <h1 id="welcome-title" class="text-3xl md:text-4xl font-extrabold text-purple-600 mb-4">Welcome to E-Worksheet</h1>
      <p class="text-gray-600 text-lg mb-2">Learn Procedure Text through simple steps and fun DIY activities.</p>
      <p class="text-gray-500 mb-8">Click <strong>📖 Material</strong> to learn and click <strong>📝 Quiz</strong> to practice!</p>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 max-w-xl mx-auto"><button onclick="showPage('page-material')" class="bg-gradient-to-r from-blue-500 to-cyan-500 text-white font-bold py-6 px-8 rounded-2xl btn-bounce flex items-center justify-center gap-3 text-xl"> <span class="text-3xl">📖</span> Material </button> <button onclick="showPage('page-quiz-menu')" class="bg-gradient-to-r from-orange-500 to-yellow-500 text-white font-bold py-6 px-8 rounded-2xl btn-bounce flex items-center justify-center gap-3 text-xl"> <span class="text-3xl">📝</span> Quiz </button>
      </div>
      <div class="mt-8 pt-4 border-t border-gray-100 flex gap-4 justify-center"><button onclick="logout()" class="text-gray-400 hover:text-red-500 transition-colors text-sm"> Logout </button> <span class="text-gray-300">•</span> <button onclick="showPage('page-admin-login')" class="text-gray-400 hover:text-purple-500 transition-colors text-sm"> Admin </button>
      </div>
     </div>
    </div>
   </div><!-- Page 4: Material -->
   <div id="page-material" class="min-h-full p-4 hidden">
    <div class="max-w-3xl mx-auto fade-in">
     <div class="bg-white rounded-3xl card-shadow p-6 mb-4"><button onclick="showPage('page-student-home')" class="text-purple-500 mb-4 flex items-center gap-2 hover:text-purple-700 transition-colors"> ← Back to Home </button>
      <h1 class="text-3xl font-extrabold text-purple-600 flex items-center gap-3"><span>📖</span> Learning Material</h1>
     </div>
     <div class="material-card fade-in">
      <h2 class="text-2xl font-bold text-blue-600 mb-4">📖 Procedure Text</h2>
      <div class="space-y-4">
       <div class="bg-blue-50 rounded-xl p-4 border-l-4 border-blue-500">
        <h3 class="font-bold text-blue-700 mb-2">📌 Definition</h3>
        <p class="text-gray-700">Procedure text is a text that explains the steps of how to make or do something clearly and in order.</p>
       </div>
       <div class="bg-green-50 rounded-xl p-4 border-l-4 border-green-500">
        <h3 class="font-bold text-green-700 mb-2">🎯 Purpose</h3>
        <p class="text-gray-700">The purpose of procedure text is to give clear instructions to the reader.</p>
       </div>
       <div class="bg-orange-50 rounded-xl p-4 border-l-4 border-orange-500">
        <h3 class="font-bold text-orange-700 mb-3">📍 Where We Find Procedure Text</h3>
        <ul class="text-gray-700 space-y-1">
         <li>✓ Recipe instructions</li>
         <li>✓ Instruction manuals</li>
         <li>✓ How to guides</li>
         <li>✓ DIY projects</li>
        </ul>
       </div>
      </div>
     </div>
     <div class="material-card fade-in">
      <h2 class="text-2xl font-bold text-purple-600 mb-4">🔧 Structure and Language Features of Procedure Text</h2>
      <div class="space-y-4">
       <div class="bg-purple-50 rounded-xl p-4 border-l-4 border-purple-500">
        <h3 class="font-bold text-purple-700 mb-3">📚 Generic Structure</h3>
        <div class="space-y-2 text-gray-700">
         <p><strong>Goal:</strong> explains what we will make or do.</p>
         <p><strong>Materials:</strong> mentions the tools or materials needed.</p>
         <p><strong>Steps:</strong> explains how to do the activity in order.</p>
        </div>
       </div>
       <div class="bg-pink-50 rounded-xl p-4 border-l-4 border-pink-500">
        <h3 class="font-bold text-pink-700 mb-3">✍️ Language Features</h3>
        <ul class="text-gray-700 space-y-1">
         <li>✓ Imperative verbs (command words)</li>
         <li>✓ Action verbs</li>
         <li>✓ Sequence connectors (first, next, then, after that, finally)</li>
         <li>✓ Simple present tense</li>
        </ul>
       </div>
      </div>
     </div>
     <div class="material-card fade-in">
      <h2 class="text-2xl font-bold text-green-600 mb-4">✏️ How to Make a Pencil Case from a Recycled Bottle</h2>
      <div class="space-y-4">
       <div class="bg-green-50 rounded-xl p-4 border-l-4 border-green-500">
        <h3 class="font-bold text-green-700 mb-2">🎯 Goal</h3>
        <p class="text-gray-700">Make a pencil case using a recycled plastic bottle.</p>
       </div>
       <div class="bg-cyan-50 rounded-xl p-4 border-l-4 border-cyan-500">
        <h3 class="font-bold text-cyan-700 mb-3">🛠️ Tools and Materials</h3>
        <ul class="text-gray-700 space-y-1">
         <li>• Recycled plastic bottle</li>
         <li>• Scissors</li>
         <li>• Zipper</li>
         <li>• Glue</li>
         <li>• Beads and stickers</li>
        </ul>
       </div>
       <div class="bg-indigo-50 rounded-xl p-4 border-l-4 border-indigo-500">
        <h3 class="font-bold text-indigo-700 mb-3">📝 Steps</h3>
        <ol class="text-gray-700 space-y-2 list-decimal list-inside">
         <li>First, clean the recycled plastic bottle.</li>
         <li>Next, cut the bottle into two parts.</li>
         <li>Then, attach the zipper using glue.</li>
         <li>After that, wait for the glue to dry.</li>
         <li>Then, decorate the pencil case with beads and stickers.</li>
         <li>Finally, the pencil case is ready to use.</li>
        </ol>
       </div>
      </div>
     </div>
     <div class="material-card fade-in">
      <h2 class="text-2xl font-bold text-red-600 mb-4">🏠 How to Make a House from Popsicle Sticks</h2>
      <div class="space-y-4">
       <div class="bg-red-50 rounded-xl p-4 border-l-4 border-red-500">
        <h3 class="font-bold text-red-700 mb-3">🛠️ Tools and Materials</h3>
        <ul class="text-gray-700 space-y-1">
         <li>• Popsicle sticks</li>
         <li>• Glue</li>
         <li>• Cardboard</li>
         <li>• Pencil</li>
         <li>• Ruler</li>
         <li>• Colored markers</li>
        </ul>
       </div>
       <div class="bg-amber-50 rounded-xl p-4 border-l-4 border-amber-500">
        <h3 class="font-bold text-amber-700 mb-3">📝 Steps</h3>
        <ol class="text-gray-700 space-y-2 list-decimal list-inside">
         <li>First, prepare cardboard as the house base.</li>
         <li>Next, arrange popsicle sticks on top of the cardboard.</li>
         <li>Then, glue each stick one by one to form the walls.</li>
         <li>After that, make a roof using popsicle sticks.</li>
         <li>Next, color the popsicle stick house with colored markers.</li>
         <li>Finally, wait for the glue to dry and the popsicle stick house is ready to display.</li>
        </ol>
       </div>
      </div>
     </div>
     <div class="text-center pb-8"><button onclick="showPage('page-quiz-menu')" class="bg-gradient-to-r from-orange-500 to-yellow-500 text-white font-bold py-4 px-8 rounded-xl btn-bounce inline-flex items-center gap-2"> <span>📝</span> Ready to Take the Quiz! </button>
     </div>
    </div>
   </div><!-- Page 5: Quiz Menu -->
   <div id="page-quiz-menu" class="min-h-full p-4 hidden">
    <div class="max-w-3xl mx-auto fade-in">
     <div class="bg-white rounded-3xl card-shadow p-6 mb-4"><button onclick="showPage('page-student-home')" class="text-purple-500 mb-4 flex items-center gap-2 hover:text-purple-700 transition-colors"> ← Back to Home </button>
      <h1 class="text-3xl font-extrabold text-purple-600 flex items-center gap-3"><span>📝</span> Quiz Menu</h1>
     </div>
     <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8"><button onclick="checkAndStartQuiz('tf')" id="btn-quiz-tf" class="bg-white rounded-2xl card-shadow p-6 text-left hover:scale-105 transition-transform quiz-btn">
       <div class="text-4xl mb-3">
        ✔️❌
       </div><h3 class="text-xl font-bold text-gray-700">True / False</h3><p class="text-gray-500 text-sm mt-1">Determine if statements are true or false</p></button> <button onclick="checkAndStartQuiz('match')" id="btn-quiz-match" class="bg-white rounded-2xl card-shadow p-6 text-left hover:scale-105 transition-transform quiz-btn">
       <div class="text-4xl mb-3">
        🔗
       </div><h3 class="text-xl font-bold text-gray-700">Match Words</h3><p class="text-gray-500 text-sm mt-1">Match words with the correct pictures</p></button> <button onclick="checkAndStartQuiz('circle')" id="btn-quiz-circle" class="bg-white rounded-2xl card-shadow p-6 text-left hover:scale-105 transition-transform quiz-btn">
       <div class="text-4xl mb-3">
        ⭕
       </div><h3 class="text-xl font-bold text-gray-700">Circle Words</h3><p class="text-gray-500 text-sm mt-1">Choose the correct word</p></button> <button onclick="checkAndStartQuiz('complex')" id="btn-quiz-complex" class="bg-white rounded-2xl card-shadow p-6 text-left hover:scale-105 transition-transform quiz-btn">
       <div class="text-4xl mb-3">
        ⭐
       </div><h3 class="text-xl font-bold text-gray-700">Complex Multiple Choice</h3><p class="text-gray-500 text-sm mt-1">Select all correct answers</p></button>
     </div>
     <div id="all-quizzes-completed" class="hidden bg-white rounded-3xl card-shadow p-8 text-center">
      <div class="text-6xl mb-4">
       🏆
      </div>
      <h2 class="text-2xl font-bold text-green-600 mb-3">All Quizzes Completed!</h2>
      <p class="text-gray-600 mb-6">Excellent! You have completed all quizzes.</p>
      <div id="completion-summary" class="bg-green-50 rounded-2xl p-4 mb-6 text-left"></div><button onclick="showPage('page-student-home')" class="bg-gradient-to-r from-green-500 to-emerald-500 text-white font-bold py-3 px-8 rounded-xl btn-bounce"> ← Back to Home </button>
     </div>
    </div>
   </div><!-- Page 6: True/False Quiz -->
   <div id="page-quiz-tf" class="min-h-full p-4 hidden">
    <div class="max-w-3xl mx-auto fade-in">
     <div class="bg-white rounded-3xl card-shadow p-6 mb-4"><button onclick="showPage('page-quiz-menu')" class="text-purple-500 mb-4 flex items-center gap-2 hover:text-purple-700 transition-colors"> ← Back to Menu </button>
      <h1 class="text-2xl font-extrabold text-purple-600 flex items-center gap-3"><span>✔️❌</span> True / False Quiz</h1>
     </div>
     <div id="tf-quiz-container" class="space-y-4"></div><button onclick="showConfirmModal('tf')" id="tf-submit-btn" class="mt-4 w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce text-lg"> ✓ Submit </button>
     <div id="tf-result" class="hidden bg-white rounded-3xl card-shadow p-6 mt-4 text-center">
      <div class="text-5xl mb-4" id="tf-result-emoji">
       👍
      </div>
      <h2 class="text-2xl font-bold text-gray-700" id="tf-result-text">Great Job!</h2>
      <p class="text-gray-500 mt-2" id="tf-result-score">You got 5/5 correct!</p>
      <p class="text-lg font-bold text-purple-600 mt-4" id="tf-final-score">Quiz Score: 5/5 (100%)</p>
      <div class="bg-gray-50 rounded-2xl p-4 max-h-64 overflow-y-auto mt-4">
       <h3 class="font-bold text-gray-700 mb-3">Your Answers:</h3>
       <div id="tf-answer-review" class="space-y-3"></div>
      </div><button onclick="finishQuizAndCheck()" id="tf-finish-btn" class="mt-4 w-full bg-gradient-to-r from-orange-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce hidden"> 🏁 Finish </button> <button onclick="showPage('page-quiz-menu')" id="tf-next-btn" class="mt-4 w-full bg-gradient-to-r from-blue-500 to-cyan-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce"> → Next Quiz </button>
     </div>
    </div>
   </div><!-- Page 7: Match Words Quiz -->
   <div id="page-quiz-match" class="min-h-full p-4 hidden">
    <div class="max-w-3xl mx-auto fade-in">
     <div class="bg-white rounded-3xl card-shadow p-6 mb-4"><button onclick="showPage('page-quiz-menu')" class="text-purple-500 mb-4 flex items-center gap-2 hover:text-purple-700 transition-colors"> ← Back to Menu </button>
      <h1 class="text-2xl font-extrabold text-purple-600 flex items-center gap-3"><span>🔗</span> Match Words Quiz</h1>
     </div>
     <div class="bg-white rounded-2xl card-shadow p-6">
      <div class="grid grid-cols-2 gap-6">
       <div>
        <h3 class="font-bold text-gray-600 mb-3">Words</h3>
        <div id="match-words" class="space-y-3"></div>
       </div>
       <div>
        <h3 class="font-bold text-gray-600 mb-3">Pictures</h3>
        <div id="match-pictures" class="space-y-3"></div>
       </div>
      </div>
     </div><button onclick="showConfirmModal('match')" id="match-submit-btn" class="mt-4 w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce text-lg"> ✓ Submit </button>
     <div id="match-result" class="hidden bg-white rounded-3xl card-shadow p-6 mt-4 text-center">
      <div class="text-5xl mb-4">
       🎯
      </div>
      <h2 class="text-2xl font-bold text-gray-700">Perfect Match!</h2>
      <p class="text-gray-500 mt-2">You matched all words correctly!</p>
      <p class="text-lg font-bold text-purple-600 mt-4" id="match-final-score">Quiz Score: 5/5 (100%)</p><button onclick="finishQuizAndCheck()" id="match-finish-btn" class="mt-4 w-full bg-gradient-to-r from-orange-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce hidden"> 🏁 Finish </button> <button onclick="showPage('page-quiz-menu')" id="match-next-btn" class="mt-4 w-full bg-gradient-to-r from-blue-500 to-cyan-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce"> → Next Quiz </button>
     </div>
    </div>
   </div><!-- Page 8: Circle the Word Quiz -->
   <div id="page-quiz-circle" class="min-h-full p-4 hidden">
    <div class="max-w-3xl mx-auto fade-in">
     <div class="bg-white rounded-3xl card-shadow p-6 mb-4"><button onclick="showPage('page-quiz-menu')" class="text-purple-500 mb-4 flex items-center gap-2 hover:text-purple-700 transition-colors"> ← Back to Menu </button>
      <h1 class="text-2xl font-extrabold text-purple-600 flex items-center gap-3"><span>⭕</span> Circle the Word Quiz</h1>
     </div>
     <div id="circle-quiz-container" class="space-y-4"></div><button onclick="showConfirmModal('circle')" id="circle-submit-btn" class="mt-4 w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce text-lg"> ✓ Submit </button>
     <div id="circle-result" class="hidden bg-white rounded-3xl card-shadow p-6 mt-4 text-center">
      <div class="text-5xl mb-4" id="circle-result-emoji">
       🌟
      </div>
      <h2 class="text-2xl font-bold text-gray-700" id="circle-result-text">Perfect!</h2>
      <p class="text-gray-500 mt-2" id="circle-result-score">You got 5/5 correct!</p>
      <p class="text-lg font-bold text-purple-600 mt-4" id="circle-final-score">Quiz Score: 5/5 (100%)</p>
      <div class="bg-gray-50 rounded-2xl p-4 max-h-64 overflow-y-auto mt-4">
       <h3 class="font-bold text-gray-700 mb-3">Your Answers:</h3>
       <div id="circle-answer-review" class="space-y-3"></div>
      </div><button onclick="finishQuizAndCheck()" id="circle-finish-btn" class="mt-4 w-full bg-gradient-to-r from-orange-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce hidden"> 🏁 Finish </button> <button onclick="showPage('page-quiz-menu')" id="circle-next-btn" class="mt-4 w-full bg-gradient-to-r from-blue-500 to-cyan-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce"> → Next Quiz </button>
     </div>
    </div>
   </div><!-- Page 9: Complex Multiple Choice Quiz -->
   <div id="page-quiz-complex" class="min-h-full p-4 hidden">
    <div class="max-w-3xl mx-auto fade-in">
     <div class="bg-white rounded-3xl card-shadow p-6 mb-4"><button onclick="showPage('page-quiz-menu')" class="text-purple-500 mb-4 flex items-center gap-2 hover:text-purple-700 transition-colors"> ← Back to Menu </button>
      <h1 class="text-2xl font-extrabold text-purple-600 flex items-center gap-3"><span>⭐</span> Complex Multiple Choice Quiz</h1>
     </div>
     <div id="complex-quiz-container" class="space-y-4"></div><button onclick="showConfirmModal('complex')" id="complex-submit-btn" class="mt-4 w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce text-lg"> ✓ Submit </button>
     <div id="complex-result" class="hidden bg-white rounded-3xl card-shadow p-6 mt-4 text-center">
      <div class="text-5xl mb-4" id="complex-result-emoji">
       🏆
      </div>
      <h2 class="text-2xl font-bold text-gray-700" id="complex-result-text">Amazing!</h2>
      <p class="text-gray-500 mt-2" id="complex-result-score">You got 5/5 correct!</p>
      <p class="text-lg font-bold text-purple-600 mt-4" id="complex-final-score">Quiz Score: 5/5 (100%)</p>
      <div class="bg-gray-50 rounded-2xl p-4 max-h-64 overflow-y-auto mt-4">
       <h3 class="font-bold text-gray-700 mb-3">Your Answers:</h3>
       <div id="complex-answer-review" class="space-y-3"></div>
      </div><button onclick="finishAllQuizzes()" id="complex-finish-btn" class="mt-4 w-full bg-gradient-to-r from-orange-500 to-pink-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce hidden"> 🏁 Finish All </button> <button onclick="showPage('page-quiz-menu')" id="complex-next-btn" class="mt-4 w-full bg-gradient-to-r from-blue-500 to-cyan-500 text-white font-bold py-3 px-6 rounded-xl btn-bounce"> ← Back to Quiz Menu </button>
     </div>
    </div>
   </div><!-- Page 10: Admin Dashboard -->
   <div id="page-admin-dashboard" class="min-h-full p-4 md:p-8 hidden">
    <div class="max-w-6xl mx-auto fade-in"><!-- Header -->
     <div class="bg-white rounded-3xl card-shadow p-6 md:p-8 mb-6">
      <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
       <div>
        <h1 class="text-4xl font-extrabold text-gray-800 flex items-center gap-3 mb-2"><span class="text-5xl">📊</span> Quiz Results Dashboard</h1>
        <p class="text-gray-500">Monitor student quiz results in real-time</p>
       </div><button onclick="logoutAdmin()" class="bg-gradient-to-r from-red-500 to-orange-500 text-white font-bold py-3 px-8 rounded-xl btn-bounce hover:shadow-lg w-full md:w-auto"> 🚪 Logout </button>
      </div>
     </div><!-- Stats Cards -->
     <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
      <div class="bg-white rounded-2xl card-shadow p-6 text-center">
       <div class="text-4xl mb-2">
        👥
       </div>
       <p class="text-gray-500 text-sm mb-2">Total Students</p>
       <p class="text-3xl font-extrabold text-purple-600" id="total-students">0</p>
      </div>
      <div class="bg-white rounded-2xl card-shadow p-6 text-center">
       <div class="text-4xl mb-2">
        📋
       </div>
       <p class="text-gray-500 text-sm mb-2">Total Quizzes Completed</p>
       <p class="text-3xl font-extrabold text-blue-600" id="total-quizzes">0</p>
      </div>
      <div class="bg-white rounded-2xl card-shadow p-6 text-center">
       <div class="text-4xl mb-2">
        ⭐
       </div>
       <p class="text-gray-500 text-sm mb-2">Average Score</p>
       <p class="text-3xl font-extrabold text-green-600" id="average-score">0%</p>
      </div>
     </div><!-- Table -->
     <div class="bg-white rounded-3xl card-shadow overflow-hidden">
      <div class="p-6 border-b border-gray-200">
       <h2 class="text-lg font-bold text-gray-800">Student Performance</h2>
      </div>
      <div class="overflow-x-auto">
       <table class="w-full">
        <thead class="bg-gradient-to-r from-purple-500 to-pink-500 text-white">
         <tr>
          <th class="px-4 md:px-6 py-4 text-left text-xs md:text-sm font-bold">No.</th>
          <th class="px-4 md:px-6 py-4 text-left text-xs md:text-sm font-bold">Student Name</th>
          <th class="px-4 md:px-6 py-4 text-center text-xs md:text-sm font-bold">✔️❌<br>
           True/False</th>
          <th class="px-4 md:px-6 py-4 text-center text-xs md:text-sm font-bold">🔗<br>
           Match Words</th>
          <th class="px-4 md:px-6 py-4 text-center text-xs md:text-sm font-bold">⭕<br>
           Circle Words</th>
          <th class="px-4 md:px-6 py-4 text-center text-xs md:text-sm font-bold">⭐<br>
           Complex Choice</th>
         </tr>
        </thead>
        <tbody id="admin-table-body" class="divide-y divide-gray-200">
        </tbody>
       </table>
      </div>
      <div id="no-data-message" class="text-center py-12 text-gray-500 hidden">
       <div class="text-6xl mb-4">
        📋
       </div>
       <p class="text-lg font-semibold">No quiz results yet</p>
       <p class="text-sm mt-2">Quiz results will appear here after students complete their quizzes.</p>
      </div>
     </div>
    </div>
   </div>
  </div>
  <script>
    const defaultConfig = {
      app_logo: '📚',
      app_title: 'English E-Worksheet',
      tagline: 'Learn English in a fun way!',
      welcome_message: 'Welcome to E-Worksheet'
    };
    
    let currentStudent = '';
    let selectedWord = null;
    let completedQuizzes = new Set();
    let pendingQuizType = null;
    let quizResults = [];
    
    const tfQuestions = [
      { statement: "The text explains how to make a house from popsicle sticks.", answer: true },
      { statement: "Coloring the house is the first step.", answer: false },
      { statement: "Cardboard is used as the base for the house.", answer: true },
      { statement: "Glue is used to stick the sticks together.", answer: true },
      { statement: "The roof is made before the walls.", answer: false }
    ];
    
    const matchData = [
      { word: "Glue", picture: "🧴", id: 1 },
      { word: "Scissors", picture: "✂️", id: 2 },
      { word: "Plastic bottle", picture: "🍾", id: 3 },
      { word: "Beads", picture: "💎", id: 4 },
      { word: "Colored markers", picture: "🖍️", id: 5 }
    ];
    
    const circleQuestions = [
      { before: "First,", options: ["prepare", "preparing"], answer: "prepare", after: "all materials." },
      { before: "Next,", options: ["insert", "inserting"], answer: "insert", after: "pencils into the bottle." },
      { before: "Then,", options: ["close", "closing"], answer: "close", after: "the bottle with a cap." },
      { before: "After that,", options: ["decorate", "decorating"], answer: "decorate", after: "the pencil case with stickers." },
      { before: "Finally, the pencil case is", options: ["ready", "readying"], answer: "ready", after: "to use." }
    ];
    
    const complexQuestions = [
      {
        question: "What materials are needed to make a pencil case?",
        options: ["Plastic bottle", "Glue", "Glass bottle", "Scissors"],
        answers: [0, 1, 3]
      },
      {
        question: "Which sentence shows the steps of the procedure?",
        options: ["Cut the bottle into two parts.", "The bottle is blue.", "Attach the zipper with glue.", "I like making a pencil case."],
        answers: [0, 2]
      },
      {
        question: "Which words show the sequence of steps?",
        options: ["First", "Bottle", "Next", "Finally"],
        answers: [0, 2, 3]
      },
      {
        question: "Which verbs are used in procedure text?",
        options: ["Cut", "Open", "Sticker", "Zipper"],
        answers: [0, 1]
      },
      {
        question: "Which sentence uses imperative verbs?",
        options: ["Clean the recycled plastic bottle.", "The bottle has been cleaned.", "Cut the bottle into two parts.", "The sticker is very beautiful."],
        answers: [0, 2]
      }
    ];
    
    let tfAnswers = {};
    let circleAnswers = {};
    let complexAnswers = {};
    let matchAttempts = {};

    // Data SDK Handler
    const dataHandler = {
      onDataChanged(data) {
        quizResults = data;
        populateAdminTable();
      }
    };

    // Initialize Data SDK
    async function initDataSdk() {
      if (window.dataSdk) {
        const result = await window.dataSdk.init(dataHandler);
        if (!result.isOk) {
          console.error('Failed to initialize Data SDK');
        }
      }
    }

    // Check if quiz already completed
    function checkAndStartQuiz(quizType) {
      if (completedQuizzes.has(quizType)) {
        showAlreadyCompletedModal();
        return;
      }
      
      if (quizType === 'tf') showPage('page-quiz-tf');
      else if (quizType === 'match') showPage('page-quiz-match');
      else if (quizType === 'circle') showPage('page-quiz-circle');
      else if (quizType === 'complex') showPage('page-quiz-complex');
    }

    function showAlreadyCompletedModal() {
      const modal = document.createElement('div');
      modal.className = 'fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50';
      modal.innerHTML = `
        <div class="bg-white rounded-3xl p-8 max-w-md w-full mx-4 card-shadow fade-in text-center">
          <div class="text-5xl mb-4">✅</div>
          <h2 class="text-2xl font-bold text-gray-700 mb-4">Quiz Already Completed!</h2>
          <p class="text-gray-600 mb-6">You have already taken this quiz. Each quiz can only be completed once.</p>
          <button 
            onclick="this.parentElement.parentElement.remove()"
            class="w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold py-3 rounded-xl hover:shadow-lg btn-bounce"
          >
            I understand!
          </button>
        </div>
      `;
      document.getElementById('app').appendChild(modal);
    }

    function updateQuizMenu() {
      const quizTypes = ['tf', 'match', 'circle', 'complex'];
      quizTypes.forEach(type => {
        const btn = document.getElementById(`btn-quiz-${type}`);
        const isCompleted = completedQuizzes.has(type);
        
        if (isCompleted) {
          btn.classList.add('quiz-completed', 'quiz-locked');
          btn.onclick = null;
          const icons = ['✔️❌', '🔗', '⭕', '⭐'];
          const titles = ['True / False', 'Match Words', 'Circle Words', 'Complex Choice'];
          const idx = quizTypes.indexOf(type);
          btn.innerHTML = `
            <div class="text-4xl mb-3 opacity-50">${icons[idx]}</div>
            <h3 class="text-xl font-bold text-gray-500">Completed ✓</h3>
            <p class="text-gray-400 text-sm mt-1">${titles[idx]} has been completed</p>
          `;
        }
      });

      const allCompleted = completedQuizzes.size === 4;
      document.getElementById('all-quizzes-completed').classList.toggle('hidden', !allCompleted);
      
      if (allCompleted) {
        const quizTypeNames = ['✔️❌ True/False', '🔗 Match Words', '⭕ Circle Words', '⭐ Complex Choice'];
        const summaryHTML = quizResults
          .filter(r => r.student_name === currentStudent)
          .map((r, idx) => `
            <div class="flex justify-between items-center py-2 border-b border-green-200">
              <span class="font-semibold text-gray-700">${quizTypeNames[idx]}</span>
              <span class="text-lg font-bold text-green-600">${r.score}/${r.total} (${r.percentage}%)</span>
            </div>
          `).join('');
        document.getElementById('completion-summary').innerHTML = summaryHTML || '<p class="text-gray-600">Loading...</p>';
      }
    }

    function finishQuizAndCheck() {
      if (completedQuizzes.size === 4) {
        const totalScore = quizResults
          .filter(r => r.student_name === currentStudent)
          .reduce((sum, r) => sum + r.score, 0);
        const totalQuestions = quizResults
          .filter(r => r.student_name === currentStudent)
          .reduce((sum, r) => sum + r.total, 0);
        const finalPercentage = Math.round((totalScore / totalQuestions) * 100);
        
        document.getElementById('thankyou-score-text').textContent = `Your Final Score: ${totalScore}/${totalQuestions} (${finalPercentage}%)`;
        document.getElementById('thankyou-modal').classList.remove('hidden');
      } else {
        showPage('page-quiz-menu');
        updateQuizMenu();
      }
    }

    function finishAllQuizzes() {
      const totalScore = quizResults
        .filter(r => r.student_name === currentStudent)
        .reduce((sum, r) => sum + r.score, 0);
      const totalQuestions = quizResults
        .filter(r => r.student_name === currentStudent)
        .reduce((sum, r) => sum + r.total, 0);
      const finalPercentage = Math.round((totalScore / totalQuestions) * 100);
      
      document.getElementById('thankyou-score-text').textContent = `Your Final Score: ${totalScore}/${totalQuestions} (${finalPercentage}%)`;
      document.getElementById('thankyou-modal').classList.remove('hidden');
    }

    // Confirmation Modal
    function showConfirmModal(quizType) {
      pendingQuizType = quizType;
      document.getElementById('confirmation-modal').classList.remove('hidden');
    }

    function cancelConfirm() {
      document.getElementById('confirmation-modal').classList.add('hidden');
      pendingQuizType = null;
    }

    async function confirmSubmit() {
      document.getElementById('confirmation-modal').classList.add('hidden');
      
      if (pendingQuizType === 'tf') {
        await checkTFQuiz();
      } else if (pendingQuizType === 'match') {
        await completeMatchQuiz();
      } else if (pendingQuizType === 'circle') {
        await checkCircleQuiz();
      } else if (pendingQuizType === 'complex') {
        await checkComplexQuiz();
      }
      
      pendingQuizType = null;
    }

    function closeThankyouAndReturn() {
      document.getElementById('thankyou-modal').classList.add('hidden');
      logout();
    }

    // Page Navigation
    function showPage(pageId) {
      document.querySelectorAll('#app > div:not(#confirmation-modal)').forEach(page => {
        page.classList.add('hidden');
      });
      document.getElementById(pageId).classList.remove('hidden');
      
      if (pageId === 'page-quiz-tf') initTFQuiz();
      if (pageId === 'page-quiz-match') initMatchQuiz();
      if (pageId === 'page-quiz-circle') initCircleQuiz();
      if (pageId === 'page-quiz-complex') initComplexQuiz();
      if (pageId === 'page-quiz-menu') updateQuizMenu();
    }
    
    function studentLogin() {
      const nameInput = document.getElementById('student-name');
      const name = nameInput.value.trim();
      if (name) {
        currentStudent = name;
        completedQuizzes.clear();
        
        // Check which quizzes this student already completed
        quizResults
          .filter(r => r.student_name === name)
          .forEach(r => {
            if (r.quiz_type.includes('True') || r.quiz_type.includes('Benar')) completedQuizzes.add('tf');
            else if (r.quiz_type.includes('Match') || r.quiz_type.includes('Pasangkan')) completedQuizzes.add('match');
            else if (r.quiz_type.includes('Circle') || r.quiz_type.includes('Lingkari')) completedQuizzes.add('circle');
            else if (r.quiz_type.includes('Complex') || r.quiz_type.includes('Kompleks')) completedQuizzes.add('complex');
          });
        
        showPage('page-student-home');
      } else {
        nameInput.style.borderColor = '#ef4444';
      }
    }
    
    function adminLogin() {
      const username = document.getElementById('admin-username').value;
      const password = document.getElementById('admin-password').value;
      const errorEl = document.getElementById('admin-error');
      
      if (username === 'admin' && password === 'admin') {
        errorEl.classList.add('hidden');
        showAdminDashboard();
      } else {
        errorEl.classList.remove('hidden');
      }
    }
    
    function logout() {
      currentStudent = '';
      completedQuizzes.clear();
      document.getElementById('student-name').value = '';
      showPage('page-student-login');
    }

    // True/False Quiz
    function initTFQuiz() {
      tfAnswers = {};
      const container = document.getElementById('tf-quiz-container');
      document.getElementById('tf-result').classList.add('hidden');
      document.getElementById('tf-submit-btn').style.display = 'block';
      document.getElementById('tf-finish-btn').style.display = 'none';
      document.getElementById('tf-next-btn').style.display = 'block';
      
      container.innerHTML = tfQuestions.map((q, i) => `
        <div class="bg-white rounded-2xl card-shadow p-4 quiz-option" id="tf-q${i}">
          <p class="text-gray-700 mb-3"><span class="font-bold text-purple-500">${i + 1}.</span> ${q.statement}</p>
          <div class="flex gap-3">
            <button 
              onclick="answerTF(${i}, true)"
              class="flex-1 py-2 px-4 rounded-xl border-2 border-green-300 text-green-600 font-bold hover:bg-green-50 transition-colors"
              id="tf-${i}-true"
            >
              ✓ True
            </button>
            <button 
              onclick="answerTF(${i}, false)"
              class="flex-1 py-2 px-4 rounded-xl border-2 border-red-300 text-red-600 font-bold hover:bg-red-50 transition-colors"
              id="tf-${i}-false"
            >
              ✕ False
            </button>
          </div>
        </div>
      `).join('');
    }
    
    function answerTF(index, answer) {
      tfAnswers[index] = answer;
      
      const trueBtn = document.getElementById(`tf-${index}-true`);
      const falseBtn = document.getElementById(`tf-${index}-false`);
      
      trueBtn.classList.remove('bg-green-500', 'text-white', 'border-green-500');
      falseBtn.classList.remove('bg-red-500', 'text-white', 'border-red-500');
      
      if (answer) {
        trueBtn.classList.add('bg-green-500', 'text-white', 'border-green-500');
      } else {
        falseBtn.classList.add('bg-red-500', 'text-white', 'border-red-500');
      }
    }
    
    async function checkTFQuiz() {
      let correct = 0;
      const reviewHTML = [];
      
      tfQuestions.forEach((q, i) => {
        const userAnswer = tfAnswers[i];
        const isCorrect = userAnswer === q.answer;
        
        if (isCorrect) correct++;
        
        reviewHTML.push(`
          <div class="text-left">
            <p class="text-sm font-semibold text-gray-700 mb-1">${i + 1}. ${q.statement}</p>
            <p class="text-xs text-gray-600"><strong>Your Answer:</strong> ${userAnswer !== undefined ? (userAnswer ? 'True' : 'False') : 'Not answered'}</p>
            <p class="text-xs ${isCorrect ? 'text-green-600' : 'text-red-600'}"><strong>Correct Answer:</strong> ${q.answer ? 'True' : 'False'} ${isCorrect ? '✓' : '✕'}</p>
          </div>
        `);
      });
      
      document.getElementById('tf-submit-btn').style.display = 'none';
      const percentage = Math.round((correct / tfQuestions.length) * 100);
      
      if (correct === 5) {
        document.getElementById('tf-result-emoji').textContent = '🎉';
        document.getElementById('tf-result-text').textContent = 'Perfect!';
      } else if (correct >= 4) {
        document.getElementById('tf-result-emoji').textContent = '😊';
        document.getElementById('tf-result-text').textContent = 'Great Job!';
      } else if (correct >= 3) {
        document.getElementById('tf-result-emoji').textContent = '👍';
        document.getElementById('tf-result-text').textContent = 'Good!';
      } else if (correct >= 1) {
        document.getElementById('tf-result-emoji').textContent = '💪';
        document.getElementById('tf-result-text').textContent = 'Keep Trying!';
      } else {
        document.getElementById('tf-result-emoji').textContent = '📚';
        document.getElementById('tf-result-text').textContent = 'Study More!';
      }
      
      document.getElementById('tf-result-score').textContent = `You got ${correct}/${tfQuestions.length} correct!`;
      document.getElementById('tf-final-score').textContent = `Quiz Score: ${correct}/${tfQuestions.length} (${percentage}%)`;
      document.getElementById('tf-answer-review').innerHTML = reviewHTML.join('');
      document.getElementById('tf-result').classList.remove('hidden');
      
      // Save to Data SDK
      const result = await window.dataSdk.create({
        student_name: currentStudent,
        quiz_type: 'True / False',
        score: correct,
        total: tfQuestions.length,
        percentage: percentage,
        timestamp: new Date().toISOString()
      });
      
      if (result.isOk) {
        completedQuizzes.add('tf');
        if (completedQuizzes.size === 4) {
          document.getElementById('tf-finish-btn').style.display = 'block';
          document.getElementById('tf-next-btn').style.display = 'none';
        }
      }
    }

    // Match Quiz
    function initMatchQuiz() {
      selectedWord = null;
      matchAttempts = {};
      document.getElementById('match-result').classList.add('hidden');
      document.getElementById('match-submit-btn').style.display = 'block';
      document.getElementById('match-finish-btn').style.display = 'none';
      document.getElementById('match-next-btn').style.display = 'block';
      
      const shuffledPictures = [...matchData].sort(() => Math.random() - 0.5);
      
      document.getElementById('match-words').innerHTML = matchData.map(item => `
        <button 
          onclick="selectWord(${item.id})"
          class="w-full py-3 px-4 rounded-xl border-2 border-purple-300 text-purple-700 font-semibold hover:bg-purple-50 transition-all"
          id="word-${item.id}"
        >
          ${item.word}
        </button>
      `).join('');
      
      document.getElementById('match-pictures').innerHTML = shuffledPictures.map(item => `
        <button 
          onclick="selectPicture(${item.id})"
          class="w-full py-3 px-4 rounded-xl border-2 border-orange-300 text-3xl hover:bg-orange-50 transition-all"
          id="picture-${item.id}"
          data-locked="false"
        >
          ${item.picture}
        </button>
      `).join('');
    }
    
    function selectWord(id) {
      if (document.getElementById(`word-${id}`).classList.contains('matched')) return;
      
      document.querySelectorAll('#match-words button').forEach(btn => {
        if (!btn.classList.contains('matched')) {
          btn.classList.remove('bg-purple-500', 'text-white', 'border-purple-500');
        }
      });
      
      document.getElementById(`word-${id}`).classList.add('bg-purple-500', 'text-white', 'border-purple-500');
      selectedWord = id;
    }
    
    function selectPicture(id) {
      if (!selectedWord) return;
      if (document.getElementById(`picture-${id}`).dataset.locked === 'true') return;
      
      if (!matchAttempts) matchAttempts = {};
      matchAttempts[selectedWord] = id;
      
      document.getElementById(`word-${selectedWord}`).classList.add('bg-gray-300', 'text-white', 'border-gray-300', 'matched');
      document.getElementById(`picture-${id}`).classList.add('bg-gray-300', 'text-white', 'border-gray-300');
      document.getElementById(`picture-${id}`).dataset.locked = 'true';
      
      selectedWord = null;
    }
    
    async function completeMatchQuiz() {
      let correct = 0;
      
      matchAttempts = matchAttempts || {};
      matchData.forEach(item => {
        const userPicture = matchAttempts[item.id];
        const isCorrect = userPicture === item.id;
        if (isCorrect) correct++;
      });
      
      document.getElementById('match-submit-btn').style.display = 'none';
      const percentage = Math.round((correct / matchData.length) * 100);
      
      if (correct === 5) {
        document.querySelector('#match-result .text-5xl').textContent = '🎯';
        document.querySelector('#match-result h2').textContent = 'Perfect Match!';
      } else if (correct >= 4) {
        document.querySelector('#match-result .text-5xl').textContent = '😊';
        document.querySelector('#match-result h2').textContent = 'Great Job!';
      } else if (correct >= 3) {
        document.querySelector('#match-result .text-5xl').textContent = '👍';
        document.querySelector('#match-result h2').textContent = 'Good!';
      } else if (correct >= 1) {
        document.querySelector('#match-result .text-5xl').textContent = '💪';
        document.querySelector('#match-result h2').textContent = 'Keep Trying!';
      } else {
        document.querySelector('#match-result .text-5xl').textContent = '📚';
        document.querySelector('#match-result h2').textContent = 'Study More!';
      }
      
      document.getElementById('match-final-score').textContent = `Quiz Score: ${correct}/${matchData.length} (${percentage}%)`;
      document.getElementById('match-result').classList.remove('hidden');
      
      // Save to Data SDK
      const result = await window.dataSdk.create({
        student_name: currentStudent,
        quiz_type: 'Match Words',
        score: correct,
        total: matchData.length,
        percentage: percentage,
        timestamp: new Date().toISOString()
      });
      
      if (result.isOk) {
        completedQuizzes.add('match');
        if (completedQuizzes.size === 4) {
          document.getElementById('match-finish-btn').style.display = 'block';
          document.getElementById('match-next-btn').style.display = 'none';
        }
      }
    }

    // Circle Quiz
    function initCircleQuiz() {
      circleAnswers = {};
      const container = document.getElementById('circle-quiz-container');
      document.getElementById('circle-result').classList.add('hidden');
      document.getElementById('circle-submit-btn').style.display = 'block';
      document.getElementById('circle-finish-btn').style.display = 'none';
      document.getElementById('circle-next-btn').style.display = 'block';
      
      container.innerHTML = circleQuestions.map((q, i) => `
        <div class="bg-white rounded-2xl card-shadow p-4" id="circle-q${i}">
          <p class="text-gray-700 mb-3">
            <span class="font-bold text-purple-500">${i + 1}.</span>
            ${q.before}
            (<button onclick="answerCircle(${i}, '${q.options[0]}')" class="px-2 py-1 rounded-lg hover:bg-purple-100 font-semibold transition-colors" id="circle-${i}-${q.options[0]}">${q.options[0]}</button> / <button onclick="answerCircle(${i}, '${q.options[1]}')" class="px-2 py-1 rounded-lg hover:bg-purple-100 font-semibold transition-colors" id="circle-${i}-${q.options[1]}">${q.options[1]}</button>)
            ${q.after}
          </p>
        </div>
      `).join('');
    }
    
    function answerCircle(index, answer) {
      circleAnswers[index] = answer;
      const q = circleQuestions[index];
      
      document.getElementById(`circle-${index}-${q.options[0]}`).classList.remove('bg-purple-500', 'text-white', 'rounded-full');
      document.getElementById(`circle-${index}-${q.options[1]}`).classList.remove('bg-purple-500', 'text-white', 'rounded-full');
      
      document.getElementById(`circle-${index}-${answer}`).classList.add('bg-purple-500', 'text-white', 'rounded-full');
    }
    
    async function checkCircleQuiz() {
      let correct = 0;
      const reviewHTML = [];
      
      circleQuestions.forEach((q, i) => {
        const userAnswer = circleAnswers[i];
        const isCorrect = userAnswer === q.answer;
        
        if (isCorrect) correct++;
        
        const selectedBtn = document.getElementById(`circle-${i}-${userAnswer}`);
        const correctBtn = document.getElementById(`circle-${i}-${q.answer}`);
        
        if (isCorrect) {
          selectedBtn.classList.add('correct-answer');
        } else {
          selectedBtn.classList.add('wrong-answer');
          correctBtn.classList.add('correct-answer');
        }
        
        reviewHTML.push(`
          <div class="text-left">
            <p class="text-sm font-semibold text-gray-700 mb-1">${i + 1}. ${q.before} __ ${q.after}</p>
            <p class="text-xs text-gray-600"><strong>Your Answer:</strong> ${userAnswer || 'Not answered'}</p>
            <p class="text-xs ${isCorrect ? 'text-green-600' : 'text-red-600'}"><strong>Correct Answer:</strong> ${q.answer} ${isCorrect ? '✓' : '✕'}</p>
          </div>
        `);
      });
      
      document.getElementById('circle-submit-btn').style.display = 'none';
      const percentage = Math.round((correct / circleQuestions.length) * 100);
      
      if (correct === 5) {
        document.getElementById('circle-result-emoji').textContent = '🌟';
        document.getElementById('circle-result-text').textContent = 'Perfect!';
      } else if (correct >= 4) {
        document.getElementById('circle-result-emoji').textContent = '😊';
        document.getElementById('circle-result-text').textContent = 'Great Job!';
      } else if (correct >= 3) {
        document.getElementById('circle-result-emoji').textContent = '👍';
        document.getElementById('circle-result-text').textContent = 'Good!';
      } else if (correct >= 1) {
        document.getElementById('circle-result-emoji').textContent = '💪';
        document.getElementById('circle-result-text').textContent = 'Keep Trying!';
      } else {
        document.getElementById('circle-result-emoji').textContent = '📚';
        document.getElementById('circle-result-text').textContent = 'Study More!';
      }
      
      document.getElementById('circle-result-score').textContent = `You got ${correct}/${circleQuestions.length} correct!`;
      document.getElementById('circle-final-score').textContent = `Quiz Score: ${correct}/${circleQuestions.length} (${percentage}%)`;
      document.getElementById('circle-answer-review').innerHTML = reviewHTML.join('');
      document.getElementById('circle-result').classList.remove('hidden');
      
      // Save to Data SDK
      const result = await window.dataSdk.create({
        student_name: currentStudent,
        quiz_type: 'Circle Words',
        score: correct,
        total: circleQuestions.length,
        percentage: percentage,
        timestamp: new Date().toISOString()
      });
      
      if (result.isOk) {
        completedQuizzes.add('circle');
        if (completedQuizzes.size === 4) {
          document.getElementById('circle-finish-btn').style.display = 'block';
          document.getElementById('circle-next-btn').style.display = 'none';
        }
      }
    }

    // Complex Quiz
    function initComplexQuiz() {
      complexAnswers = {};
      const container = document.getElementById('complex-quiz-container');
      document.getElementById('complex-result').classList.add('hidden');
      document.getElementById('complex-submit-btn').style.display = 'block';
      document.getElementById('complex-finish-btn').style.display = 'none';
      document.getElementById('complex-next-btn').style.display = 'block';
      
      container.innerHTML = complexQuestions.map((q, i) => {
        const optionsHTML = q.options.map((opt, j) => `
          <button 
            onclick="answerComplex(${i}, ${j})"
            class="w-full text-left py-3 px-4 rounded-xl border-2 border-gray-300 hover:border-purple-400 hover:bg-purple-50 transition-all flex items-center gap-3 group"
            id="complex-${i}-${j}"
          >
            <div class="flex-shrink-0 w-6 h-6 rounded-md border-2 border-gray-300 flex items-center justify-center group-hover:border-purple-400 transition-colors" id="checkbox-visual-${i}-${j}">
              <span class="text-sm font-bold text-gray-400">✓</span>
            </div>
            <span class="flex-shrink-0 font-bold text-purple-500 w-6">${['A', 'B', 'C', 'D'][j]}.</span>
            <span class="text-gray-700 font-medium flex-1">${opt}</span>
          </button>
        `).join('');
        
        return `
          <div class="bg-white rounded-2xl card-shadow p-6">
            <p class="text-gray-700 font-bold mb-4"><span class="bg-purple-500 text-white rounded-full w-6 h-6 inline-flex items-center justify-center text-sm">${i + 1}</span> ${q.question}</p>
            <div class="space-y-2 pl-2">${optionsHTML}</div>
          </div>
        `;
      }).join('');
    }
    
    function answerComplex(qIndex, optIndex) {
      if (!complexAnswers[qIndex]) complexAnswers[qIndex] = [];
      
      const checkboxVisual = document.getElementById(`checkbox-visual-${qIndex}-${optIndex}`);
      const btn = document.getElementById(`complex-${qIndex}-${optIndex}`);
      
      if (complexAnswers[qIndex].includes(optIndex)) {
        complexAnswers[qIndex] = complexAnswers[qIndex].filter(i => i !== optIndex);
        checkboxVisual.classList.remove('bg-purple-500', 'border-purple-500');
        checkboxVisual.classList.add('border-gray-300', 'bg-white');
        checkboxVisual.querySelector('span').classList.add('text-gray-400');
        checkboxVisual.querySelector('span').classList.remove('text-white');
        btn.classList.remove('border-purple-500', 'bg-purple-100');
        btn.classList.add('hover:border-purple-400', 'hover:bg-purple-50', 'border-gray-300');
      } else {
        complexAnswers[qIndex].push(optIndex);
        checkboxVisual.classList.add('bg-purple-500', 'border-purple-500');
        checkboxVisual.classList.remove('border-gray-300', 'bg-white');
        checkboxVisual.querySelector('span').classList.remove('text-gray-400');
        checkboxVisual.querySelector('span').classList.add('text-white');
        btn.classList.add('border-purple-500', 'bg-purple-100');
        btn.classList.remove('hover:border-purple-400', 'hover:bg-purple-50', 'border-gray-300');
      }
    }
    
    async function checkComplexQuiz() {
      let correct = 0;
      const reviewHTML = [];
      
      complexQuestions.forEach((q, i) => {
        const userAnswers = complexAnswers[i] || [];
        const correctAnswers = q.answers;
        
        const isCorrect = userAnswers.length === correctAnswers.length &&
          userAnswers.sort().every((val, idx) => val === correctAnswers.sort()[idx]);
        
        if (isCorrect) correct++;
        
        correctAnswers.forEach(j => {
          document.getElementById(`complex-${i}-${j}`).classList.add('correct-answer');
        });
        
        userAnswers.forEach(j => {
          const btn = document.getElementById(`complex-${i}-${j}`);
          if (!isCorrect && !correctAnswers.includes(j)) {
            btn.classList.add('wrong-answer');
          }
        });
        
        reviewHTML.push(`
          <div class="text-left">
            <p class="text-sm font-semibold text-gray-700 mb-1">${i + 1}. ${q.question}</p>
            <p class="text-xs text-gray-600"><strong>Your Answer:</strong> ${userAnswers.length > 0 ? userAnswers.map(j => q.options[j]).join(', ') : 'Not answered'}</p>
            <p class="text-xs ${isCorrect ? 'text-green-600' : 'text-red-600'}"><strong>Correct Answer:</strong> ${correctAnswers.map(j => q.options[j]).join(', ')} ${isCorrect ? '✓' : '✕'}</p>
          </div>
        `);
      });
      
      document.getElementById('complex-submit-btn').style.display = 'none';
      const percentage = Math.round((correct / complexQuestions.length) * 100);
      
      if (correct === 5) {
        document.getElementById('complex-result-emoji').textContent = '🏆';
        document.getElementById('complex-result-text').textContent = 'Perfect!';
      } else if (correct >= 4) {
        document.getElementById('complex-result-emoji').textContent = '⭐';
        document.getElementById('complex-result-text').textContent = 'Excellent!';
      } else if (correct >= 3) {
        document.getElementById('complex-result-emoji').textContent = '👍';
        document.getElementById('complex-result-text').textContent = 'Good!';
      } else if (correct >= 1) {
        document.getElementById('complex-result-emoji').textContent = '📚';
        document.getElementById('complex-result-text').textContent = 'Good Effort!';
      } else {
        document.getElementById('complex-result-emoji').textContent = '🎓';
        document.getElementById('complex-result-text').textContent = 'Study More!';
      }
      
      document.getElementById('complex-result-score').textContent = `You got ${correct}/${complexQuestions.length} correct!`;
      document.getElementById('complex-final-score').textContent = `Quiz Score: ${correct}/${complexQuestions.length} (${percentage}%)`;
      document.getElementById('complex-answer-review').innerHTML = reviewHTML.join('');
      document.getElementById('complex-result').classList.remove('hidden');
      
      // Save to Data SDK
      const result = await window.dataSdk.create({
        student_name: currentStudent,
        quiz_type: 'Complex Multiple Choice',
        score: correct,
        total: complexQuestions.length,
        percentage: percentage,
        timestamp: new Date().toISOString()
      });
      
      if (result.isOk) {
        completedQuizzes.add('complex');
        document.getElementById('complex-finish-btn').style.display = 'block';
        document.getElementById('complex-next-btn').style.display = 'none';
      }
    }

    // Admin Dashboard
    function showAdminDashboard() {
      showPage('page-admin-dashboard');
    }
    
    function populateAdminTable() {
      const tableBody = document.getElementById('admin-table-body');
      const noDataMessage = document.getElementById('no-data-message');
      
      if (!quizResults || quizResults.length === 0) {
        tableBody.innerHTML = '';
        noDataMessage.classList.remove('hidden');
        document.getElementById('total-students').textContent = '0';
        document.getElementById('total-quizzes').textContent = '0';
        document.getElementById('average-score').textContent = '0%';
        return;
      }
      
      noDataMessage.classList.add('hidden');
      
      // Group results by student name
      const studentMap = {};
      quizResults.forEach(result => {
        if (!studentMap[result.student_name]) {
          studentMap[result.student_name] = {
            'True / False': null,
            'Match Words': null,
            'Circle Words': null,
            'Complex Multiple Choice': null
          };
        }
        
        // Map quiz types correctly
        let quizKey = result.quiz_type;
        if (result.quiz_type.includes('Benar') || result.quiz_type.includes('True')) quizKey = 'True / False';
        else if (result.quiz_type.includes('Pasangkan') || result.quiz_type.includes('Match')) quizKey = 'Match Words';
        else if (result.quiz_type.includes('Lingkari') || result.quiz_type.includes('Circle')) quizKey = 'Circle Words';
        else if (result.quiz_type.includes('Kompleks') || result.quiz_type.includes('Complex')) quizKey = 'Complex Multiple Choice';
        
        studentMap[result.student_name][quizKey] = result;
      });
      
      // Calculate statistics
      const totalStudents = Object.keys(studentMap).length;
      const totalQuizzes = quizResults.length;
      const averageScore = Math.round(
        quizResults.reduce((sum, r) => sum + r.percentage, 0) / totalQuizzes
      );
      
      document.getElementById('total-students').textContent = totalStudents;
      document.getElementById('total-quizzes').textContent = totalQuizzes;
      document.getElementById('average-score').textContent = averageScore + '%';
      
      // Generate table rows
      let rowNumber = 1;
      tableBody.innerHTML = Object.entries(studentMap).map(([studentName, quizzes]) => {
        const scoreCell = (result) => {
          if (!result) {
            return '<td class="px-4 md:px-6 py-3 text-center"><span class="text-sm md:text-base text-gray-400 font-semibold">—</span></td>';
          }
          const bgColor = result.percentage >= 80 ? 'bg-green-100' : result.percentage >= 60 ? 'bg-orange-100' : 'bg-red-100';
          const textColor = result.percentage >= 80 ? 'text-green-700' : result.percentage >= 60 ? 'text-orange-700' : 'text-red-700';
          const badgeColor = result.percentage >= 80 ? 'bg-green-500' : result.percentage >= 60 ? 'bg-orange-500' : 'bg-red-500';
          
          return `<td class="px-4 md:px-6 py-3 text-center">
            <div class="inline-block">
              <div class="flex flex-col items-center gap-1 ${bgColor} rounded-lg px-2 md:px-3 py-2">
                <span class="text-xs md:text-sm font-bold ${textColor}">${result.score}/${result.total}</span>
                <span class="px-2 py-0.5 rounded-full text-xs font-bold text-white ${badgeColor}">
                  ${result.percentage}%
                </span>
              </div>
            </div>
          </td>`;
        };
        
        return `
          <tr class="hover:bg-gray-50 transition-colors border-b border-gray-100">
            <td class="px-4 md:px-6 py-3 text-xs md:text-sm font-bold text-gray-600 text-center">${rowNumber++}</td>
            <td class="px-4 md:px-6 py-3 text-xs md:text-sm font-semibold text-gray-700 whitespace-nowrap">${studentName}</td>
            ${scoreCell(quizzes['True / False'])}
            ${scoreCell(quizzes['Match Words'])}
            ${scoreCell(quizzes['Circle Words'])}
            ${scoreCell(quizzes['Complex Multiple Choice'])}
          </tr>
        `;
      }).join('');
    }
    
    function logoutAdmin() {
      showPage('page-student-login');
      document.getElementById('admin-username').value = '';
      document.getElementById('admin-password').value = '';
    }

    // Element SDK
    async function onConfigChange(config) {
      const appTitle = document.getElementById('app-title');
      const logoDisplay = document.getElementById('logo-display');
      const taglineDisplay = document.getElementById('tagline-display');
      const welcomeTitle = document.getElementById('welcome-title');
      
      if (appTitle) appTitle.textContent = config.app_title || defaultConfig.app_title;
      if (logoDisplay) logoDisplay.textContent = config.app_logo || defaultConfig.app_logo;
      if (taglineDisplay) taglineDisplay.textContent = config.tagline || defaultConfig.tagline;
      if (welcomeTitle) welcomeTitle.textContent = config.welcome_message || defaultConfig.welcome_message;
    }
    
    function mapToCapabilities(config) {
      return { recolorables: [], borderables: [], fontEditable: undefined, fontSizeable: undefined };
    }
    
    function mapToEditPanelValues(config) {
      return new Map([
        ['app_logo', config.app_logo || defaultConfig.app_logo],
        ['app_title', config.app_title || defaultConfig.app_title],
        ['tagline', config.tagline || defaultConfig.tagline],
        ['welcome_message', config.welcome_message || defaultConfig.welcome_message]
      ]);
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }
    
    // Initialize on page load
    document.addEventListener('DOMContentLoaded', async () => {
      await initDataSdk();
    });
    
    document.getElementById('student-name').addEventListener('keypress', (e) => {
      if (e.key === 'Enter') studentLogin();
    });
    
    document.getElementById('admin-password').addEventListener('keypress', (e) => {
      if (e.key === 'Enter') adminLogin();
    });
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9c98d11381e14ac7',t:'MTc3MDM2MTcxMS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
