import React from 'react';
import { Feedback } from '../types';

interface FeedbackIndicatorProps {
  feedback: Feedback;
}

const FeedbackIndicator: React.FC<FeedbackIndicatorProps> = ({ feedback }) => {
  if (feedback === Feedback.None) return null;

  const isCorrect = feedback === Feedback.Correct;
  const bgColor = isCorrect ? 'bg-green-500' : 'bg-red-500';
  const iconClass = isCorrect ? 'fa-solid fa-check' : 'fa-solid fa-times';
  const text = isCorrect ? 'Correct!' : 'Try Again!';

  return (
    // FIX: The comparison `feedback !== Feedback.None` is redundant due to the early return.
    // The component is only rendered when feedback is not 'none', so opacity should always be 100.
    // This was causing a TypeScript error as the types `Feedback.Correct | Feedback.Incorrect` and `Feedback.None` have no overlap.
    <div className={`absolute inset-0 bg-opacity-80 rounded-2xl flex flex-col items-center justify-center text-white transition-opacity duration-300 opacity-100 ${bgColor}`}>
      <i className={`${iconClass} text-6xl mb-4`}></i>
      <span className="text-3xl font-bold">{text}</span>
    </div>
  );
};

export default FeedbackIndicator;
