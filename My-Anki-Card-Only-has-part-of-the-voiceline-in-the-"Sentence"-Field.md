There are times when the line termination characters cuts the sentence short in your Anki card. This is not GSM doing it, but Yomitan. The audio from GSM will be the entire line, regardless of what is in the Anki card.

For example, if the line is `ゲーマーＣ「対戦ありがとうございました。やっぱりさや猫さんにはまだまだ敵わないみたいですね」`

It might give you `対戦ありがとうございました。` OR `やっぱりさや猫さんにはまだまだ敵わないみたいですね` depending on which sentence you mine.

To remediate this. I recommend setting up a profile in Yomitan to only work on the texthooker page, and set `Sentence Termination Characters` to `Newlines only`.