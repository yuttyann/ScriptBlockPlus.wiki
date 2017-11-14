# **開発者向け CalculationValueの追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## CalculationValue実装クラスの作成
**[CalculationValue.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/other/Calculation.java)を実装してください。**
<pre>
public class Sample implements CalculationValue {

	@Override
	public double getValue(BaseOption baseOption, String name /* 変数名 */) {
                return 0.0D /* 値 */;
	}
}
</pre>

## BaseOption メソッドの「役割」
Optionの追加、削除方法を見てください([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))

## CalculationValueの追加
addCalcVariable関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<br />
<pre>
sbapi.addCalcVariable(new Sample());
</pre>

## CalculationValueの削除
removeCalcVariable関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<pre>
sbapi.removeCalcVariable(1);
</pre>