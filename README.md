# love-website
import React, { useState } from "react"; import { motion } from "framer-motion";

export default function LoveWebsite() { const [openMessage, setOpenMessage] = useState(false); const [showReasons, setShowReasons] = useState(false); const [proposal, setProposal] = useState(false);

return ( <div className="min-h-screen bg-gradient-to-b from-pink-100 to-pink-300 flex flex-col items-center justify-center text-center p-6"> {/* Title */} <motion.h1 initial={{ opacity: 0, y: -30 }} animate={{ opacity: 1, y: 0 }} className="text-5xl font-bold text-pink-600 mb-4" > For My Love ❤️ </motion.h1>

<p className="text-lg text-gray-700 mb-6">
    A little surprise made just for you 💕
  </p>

  {/* Photo */}
  <img
    src="https://via.placeholder.com/250"
    alt="memory"
    className="rounded-2xl shadow-xl mb-6"
  />

  {/* Buttons */}
  <div className="flex flex-wrap gap-4 justify-center">
    <button
      onClick={() => setOpenMessage(!openMessage)}
      className="bg-pink-500 text-white px-5 py-2 rounded-2xl shadow-lg"
    >
      💌 Message
    </button>

    <button
      onClick={() => setShowReasons(!showReasons)}
      className="bg-red-400 text-white px-5 py-2 rounded-2xl shadow-lg"
    >
      💖 Why I Love You
    </button>

    <button
      onClick={() => setProposal(!proposal)}
      className="bg-purple-500 text-white px-5 py-2 rounded-2xl shadow-lg"
    >
      💍 Click Me
    </button>
  </div>

  {/* Message */}
  {openMessage && (
    <motion.div
      initial={{ opacity: 0, scale: 0.8 }}
      animate={{ opacity: 1, scale: 1 }}
      className="mt-6 bg-white p-6 rounded-2xl shadow-xl max-w-md"
    >
      <h2 className="text-2xl text-pink-500 mb-2">Dear Love,</h2>
      <p>
        You make my life so much more beautiful and meaningful 💖
        <br /><br />
        Every moment with you feels like a dream I never want to wake up from.
      </p>
    </motion.div>
  )}

  {/* Reasons */}
  {showReasons && (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      className="mt-6 bg-white p-6 rounded-2xl shadow-xl max-w-md"
    >
      <h2 className="text-xl text-red-400 mb-2">Reasons I Love You 💖</h2>
      <ul className="text-left">
        <li>• Your smile 😊</li>
        <li>• The way you care ❤️</li>
        <li>• You make me happy always 💕</li>
        <li>• You are my everything 💫</li>
      </ul>
    </motion.div>
  )}

  {/* Proposal */}
  {proposal && (
    <motion.div
      initial={{ opacity: 0, scale: 0.8 }}
      animate={{ opacity: 1, scale: 1 }}
      className="mt-6 bg-white p-6 rounded-2xl shadow-xl max-w-md"
    >
      <h2 className="text-2xl text-purple-500 mb-4">
        Will you always be mine? 💍
      </h2>
      <div className="flex gap-4 justify-center">
        <button className="bg-green-500 text-white px-4 py-2 rounded-xl">
          Yes 💖
        </button>
        <button
          onMouseEnter={(e) => {
            e.target.style.position = "absolute";
            e.target.style.left = Math.random() * 300 + "px";
            e.target.style.top = Math.random() * 300 + "px";
          }}
          className="bg-red-500 text-white px-4 py-2 rounded-xl"
        >
          No 😢
        </button>
      </div>
    </motion.div>
  )}

  {/* Music */}
  <audio autoPlay loop>
    <source src="your-song.mp3" type="audio/mpeg" />
  </audio>

  <p className="mt-10 text-sm text-gray-600">Made with ❤️ just for you</p>
</div>

); }
