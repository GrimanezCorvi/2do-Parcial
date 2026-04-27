# 2do-Parcial
interface Props {
  title: string;
  subtitle: string;
}

const ResultHeader = ({ title, subtitle }: Props) => {
  return (
    <div className="result-header">
      <h2>{title}</h2>
      <p>{subtitle}</p>
    </div>
  );
};

export default ResultHeader;