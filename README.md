import React, { useState, useEffect } from "react";
import { motion } from "framer-motion";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Heart } from "lucide-react";

export default function ValentineApp() {
  const [timeTogether, setTimeTogether] = useState(0);
  const [showMessage, setShowMessage] = useState(false);

  // contador simbólico (segundos desde que se abre la app)
  useEffect(() => {
    const interval = setInterval(() => {
      setTimeTogether((prev) => prev + 1);
    }, 1000);
    return () => clearInterval(interval);
  }, []);

  return (
    <div className="min-h-screen flex items-center justify-center bg-gradient-to-br from-pink-400 via-rose-400 to-red-500 p-6 overflow-hidden">
      {/* corazones flotantes */}
      {[...Array(10)].map((_, i) => (
        <motion.div
          key={i}
          initial={{ y: "100%", opacity: 0 }}
          animate={{ y: "-120%", opacity: [0, 1, 0] }}
          transition={{
            duration: 6 + i,
            repeat: Infinity,
            delay: i * 0.8,
          }}
          className="absolute text-white/40"
          style={{ left: `${i * 10}%` }}
        >
          <Heart size={24} />
        </motion.div>
      ))}

      <motion.div
        initial={{ opacity: 0, scale: 0.9 }}
        animate={{ opacity: 1, scale: 1 }}
        transition={{ duration: 0.8 }}
        className="w-full max-w-xl"
      >
        <Card className="backdrop-blur-xl bg-white/20 border-none shadow-2xl rounded-2xl">
          <CardContent className="p-8 text-center space-y-6">
            <motion.h1
              initial={{ y: -20, opacity: 0 }}
              animate={{ y: 0, opacity: 1 }}
              className="text-4xl font-bold text-white"
            >
              💖 Feliz San Valentín 💖
            </motion.h1>

            <p className="text-white/90 text-lg">
              Esta pequeña app es solo para recordarte cuánto te quiero ❤️
            </p>

            <motion.div
              animate={{ scale: [1, 1.1, 1] }}
              transition={{ duration: 1.5, repeat: Infinity }}
              className="flex justify-center"
            >
              <Heart size={60} className="text-white" />
            </motion.div>

            <p className="text-white/80">
              Tiempo simbólico juntos: <br />
              <span className="text-2xl font-semibold">{timeTogether} segundos 💕</span>
            </p>

            <Button
              onClick={() => setShowMessage(true)}
              className="bg-white text-pink-500 hover:bg-pink-100 font-semibold"
            >
              Presiona aquí ❤️
            </Button>

            {showMessage && (
              <motion.div
                initial={{ opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                className="text-white text-lg bg-white/20 p-4 rounded-xl"
              >
                Gracias por estar en mi vida. ✨<br />
                Eres mi persona favorita, mi paz y mi alegría.
                <br />
                Te amo muchísimo ❤️
              </motion.div>
            )}
          </CardContent>
        </Card>
      </motion.div>
    </div>
  );
}
